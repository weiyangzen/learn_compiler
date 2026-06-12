# Research: sources/linux/drivers/infiniband/core/ucma.c

## Purpose

This file implements the userspace RDMA Connection Manager character device exposed as `infiniband/rdma_cm`. It translates `rdma_user_cm.h` write commands into `rdma_cm` operations, owns per-file connection-manager contexts, queues RDMA CM events back to userspace, and registers sysfs, sysctl, and RDMA netlink discovery metadata for the user CM ABI.

## Important APIs/Data Structures

- `struct ucma_file` is the per-open file state. It owns the file mutex, context list, pending event list, and poll wait queue.
- `struct ucma_context` wraps a userspace-visible RDMA CM ID. It stores the xarray ID, `rdma_cm_id`, UID, refcount/completion teardown state, multicast list, per-context mutex, backlog counter, and deferred close work.
- `struct ucma_multicast` represents a joined multicast group, including its xarray ID, owning context, UID, join state, event accounting, and address.
- `struct ucma_event` is the queued userspace event object. It carries the response ABI struct, optional multicast pointer, and optional connection-request context for accepted connections.
- Global `ctx_table` and `multicast_table` are `DEFINE_XARRAY_ALLOC` maps from userspace handles to contexts or multicast joins.
- `ucma_cmd_table[]` maps `RDMA_USER_CM_CMD_*` command numbers to handlers such as `ucma_create_id`, `ucma_destroy_id`, `ucma_connect`, `ucma_listen`, `ucma_join_multicast`, and `ucma_migrate_id`.

## Control Flow

- Module initialization registers the misc device, creates the `abi_version` sysfs file, installs `net/rdma_ucm/max_backlog`, and registers the `rdma_cm` `ib_client`. Cleanup unwinds those registrations in reverse.
- `ucma_open()` allocates a fresh `ucma_file`; `ucma_write()` validates the user command header, uses `array_index_nospec()` on the command selector, dispatches through `ucma_cmd_table[]`, and returns the full write length on success.
- `ucma_create_id()` allocates a `ucma_context`, creates a user RDMA CM ID with `rdma_create_user_id()`, publishes the handle to userspace, and then inserts the context into the per-file list and global xarray.
- RDMA CM callbacks enter `ucma_event_handler()`. Normal events become `ucma_event` entries on the owning file event list; connect requests allocate a child context in `ucma_connect_event_handler()` and attach it to the delivered event.
- Userspace consumes events through `RDMA_USER_CM_CMD_GET_EVENT`, implemented by `ucma_get_event()`, which blocks unless the fd is nonblocking, copies `rdma_ucm_event_resp` to userspace, updates event counters, and handles listen backlog accounting.
- Address, route, query, connect, listen, accept, reject, disconnect, QP-attribute, option, notify, multicast join/leave, migrate, and synthetic CM event commands all follow the same pattern: copy an ABI request, look up a live context, serialize selected operations with `ctx->mutex`, call an `rdma_*` helper, and drop the context reference.
- Destruction removes the object from the xarray with an `XA_ZERO_ENTRY` transition, cancels or runs close work, destroys the underlying `rdma_cm_id`, purges queued events and multicast entries, reports delivered event counts, and frees the context.

## Dependencies

- Kernel facilities: misc devices, sysctl, sysfs attributes, xarrays, wait queues, workqueues, mutexes, completions, refcounts, `uaccess`, file descriptor lookup, and speculative-execution-safe indexing.
- RDMA CM and address APIs: `rdma_create_user_id`, `rdma_destroy_id`, `rdma_bind_addr`, `rdma_resolve_addr`, `rdma_resolve_route`, `rdma_connect_ece`, `rdma_accept_ece`, `rdma_listen`, `rdma_join_multicast`, `rdma_leave_multicast`, and `rdma_set_ib_path`.
- RDMA marshaling helpers convert kernel address, path, AH, and QP attributes into userspace ABI structures.
- `core_priv.h` supplies RDMA core internal helpers such as `ib_register_client()` integration and file-access checks.

## Integration Points

- Userspace libraries interact through the write-based `/dev/infiniband/rdma_cm` ABI described by `rdma_user_cm.h`, plus `poll()` for event readiness.
- The file is an RDMA `ib_client` named `rdma_cm`, so RDMA netlink can query the global character device and ABI version.
- CM event delivery is tied directly to the `rdma_cm_id` callback context, and device-removal events queue `close_work` to safely destroy the backing ID after in-flight handlers complete.
- Route and address queries integrate with InfiniBand SA paths, RoCE GID conversion, iWARP address data, and OPA path conversion where relevant.
- Multicast commands bridge userspace handles to `rdma_join_multicast()` private callback data so join/error events can report the multicast handle rather than only the parent context.

## Risks

- Lifetime handling is subtle. Contexts may be public in `ctx_table`, temporarily hidden with `XA_ZERO_ENTRY`, referenced by callbacks, queued close work, multicast entries, and pending connect-request events.
- Lock ordering matters across `ctx_table` xarray locks, per-file mutexes, per-context mutexes, and `rdma_lock_handler()`. Incorrect reordering could race migration, event creation, or destruction.
- Connect-request backlog accounting spans callback entry, event delivery, and `GET_EVENT`; missed increments or decrements can reject valid connections or overrun the configured backlog.
- User ABI compatibility is intentionally lenient in places, such as old 32-bit event response sizes and variable `connect`/`accept` structures with optional ECE fields.
- Device removal leaves `ctx->cm_id` unavailable after deferred close. Any path that reads the CM ID without holding a valid context reference and checking device state can fault or use stale resources.

## Test/Build Signals

- Build signal: this file must compile with RDMA CM, xarray, sysctl, and misc-device support, and its `module_init(ucma_init)` path must resolve `RDMA_USER_CM_ABI_VERSION`.
- Runtime signal: `/dev/infiniband/rdma_cm` and the `abi_version` sysfs attribute appear after module load, and `net/rdma_ucm/max_backlog` is registered.
- ABI signal: create/destroy ID, bind/resolve/connect/listen/accept/reject/disconnect, query, multicast join/leave, migrate ID, and event polling exercise distinct command table entries.
- Failure signal: invalid handles should return `-ENOENT`, wrong-file handles `-EINVAL`, destroyed IDs `-ENXIO`, unsupported commands `-ENOSYS`, and small response buffers `-ENOSPC`.
