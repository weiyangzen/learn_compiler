# Research: sources/linux/drivers/block/nbd.c

## Purpose
`nbd.c` implements the Linux Network Block Device driver. It presents local block disks whose requests are serialized onto TCP or Unix stream sockets, and it supports both legacy ioctl control and generic-netlink-based lifecycle management.

## Important APIs/data structures
- `struct nbd_device` is the lifetime owner for each exported block device, holding `gendisk`, blk-mq tag set, config pointers, workqueues, refs, and flags.
- `struct nbd_config` stores mutable connection state: server flags, socket array, connection counters, block size, capacity, debugfs state, and runtime flags.
- `struct nbd_sock` wraps one transport socket plus send-path locking, a partially sent pending request, dead/fallback state, and deferred work.
- `struct nbd_cmd` is the per-request blk-mq PDU with lock, retry state, status, and command cookie metadata.
- `nbd_queue_rq()` is the blk-mq request entry point. It serializes access through `cmd->lock` and dispatches to `nbd_handle_cmd()`.
- `nbd_send_cmd()`, `sock_xmit()`, `nbd_read_reply()`, `nbd_handle_reply()`, and `recv_work()` implement wire protocol transmission and completion.
- `nbd_ioctl()` / `__nbd_ioctl()` implement legacy control operations such as `NBD_SET_SOCK`, `NBD_SET_SIZE`, `NBD_SET_TIMEOUT`, and `NBD_DO_IT`.
- `nbd_genl_connect()`, `nbd_genl_disconnect()`, `nbd_genl_reconfigure()`, and `nbd_genl_status()` provide the modern generic netlink control plane.
- `nbd_init()` and `nbd_cleanup()` register block, netlink, debugfs, and initial device objects.

## Control flow
- Module initialization validates `max_part` and `nbds_max`, registers the fixed NBD block major, allocates the deletion workqueue, registers the generic-netlink family, initializes debugfs, and pre-creates `nbd%d` devices with `nbd_dev_add()`.
- `nbd_open()` ensures a config exists, creating one lazily with `nbd_alloc_and_init_config()` if needed, and takes refs so a disk can be configured later.
- Legacy setup uses ioctls. Users add sockets with `NBD_SET_SOCK`, size/flags with `NBD_SET_SIZE*` and `NBD_SET_FLAGS`, and then start service via `NBD_DO_IT`, which calls `nbd_start_device_ioctl()`.
- Netlink setup uses `nbd_genl_connect()`: select or allocate an index, allocate a fresh config, set size/flags/timeouts, add one or more sockets, optionally record a backend identifier, and call `nbd_start_device()`.
- `nbd_start_device()` updates the number of hardware queues to match live connections, publishes sysfs/debug metadata, launches one `recv_work()` worker per connection, and sets disk capacity and block size.
- Request submission enters `nbd_queue_rq()`, which locks the command, clears requeue state, and calls `nbd_handle_cmd()`. That function selects a live socket, starts the blk-mq request, enforces one pending partial-send request per socket, and hands off to `nbd_send_cmd()`.
- Replies are received in `recv_work()`, decoded by `nbd_read_reply()` and `nbd_handle_reply()`, and used to complete or requeue blk-mq requests.
- Disconnect/reconfiguration paths mark runtime flags, send disconnect requests, shut sockets down, flush recv workqueues, cancel or requeue inflight requests, and eventually drop config refs in `nbd_config_put()`.

## Dependencies
- Block layer and blk-mq for request lifecycle, timeouts, disk creation, and queue resizing.
- Kernel sockets/network stack for TCP or Unix stream transport, sendmsg/recvmsg style IO, and socket lifetime management.
- Generic netlink for modern control-plane operations and multicast dead-link notifications.
- Debugfs and sysfs for observability (`pid`, `backend`, task/flag debug state).
- Classic `linux/nbd.h` protocol definitions and tracepoints from `trace/events/nbd.h`.

## Integration points
- Exposes block devices under major `NBD_MAJOR`.
- Supports two user-space control planes: block-device ioctls and the `NBD_GENL_FAMILY_NAME` generic-netlink family.
- Integrates with sysfs through `pid` and `backend` device attributes and with debugfs through per-device inspection files when enabled.
- Uses workqueues for recv threads and asynchronous dead-link notification, and it cooperates with blk-mq queue freezing/unfreezing when mutating connection arrays.

## Risks
- The driver is highly concurrent: request submission, send-side partial writes, recv workers, disconnects, queue freezing, and reference counting all interact. Refcount or lock mistakes can leak configs or complete requests incorrectly.
- Partial-send handling is subtle. `nsock->pending`, `NBD_CMD_PARTIAL_SEND`, and delayed work must stay consistent to avoid duplicate transmission or use-after-free.
- The file supports both ioctl and netlink control paths, which increases state-machine complexity and creates “allowed only from one API” edge cases.
- Reconnect and multi-connection logic depend on server capability flags and live-connection accounting; mistakes can break failover or queue mapping.
- Cleanup is deliberately careful because workers may still hold config refs. Regressions in teardown can cause device leaks or workqueue destruction races.

## Test/build signals
- Build signals are `module_init(nbd_init)`/`module_exit(nbd_cleanup)`, successful registration of the block major, and generic-netlink family registration.
- Runtime signals include sysfs `pid`/`backend` files, debugfs nodes, status replies from `NBD_CMD_STATUS`, and multicast `NBD_CMD_LINK_DEAD` events.
- The code contains many validation errors for illegal indexes, incompatible sockets, missing attributes, and unsupported multi-connection servers, which are useful bring-up signals.
- There are no in-file unit tests; effective coverage requires exercising connect, IO, timeout, reconnect, and disconnect paths from user space.
