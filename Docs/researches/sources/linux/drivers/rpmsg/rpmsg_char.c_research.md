# Research: sources/linux/drivers/rpmsg/rpmsg_char.c

## Purpose
This file implements the userspace character-device interface for rpmsg endpoints. It exposes `/dev/rpmsgN` endpoint devices, queues inbound messages into sk_buffs, sends user writes through rpmsg endpoint operations, and supports endpoint destruction and flow-control ioctls.

## Important APIs and data structures
The primary structure is `struct rpmsg_eptdev`, containing the endpoint device, cdev, parent rpmsg device, channel info, endpoint locks, inbound skb queue, wait queue, default endpoint pointer, and flow-control state. Public helpers are `rpmsg_chrdev_eptdev_create()` and `rpmsg_chrdev_eptdev_destroy()`. The file operations are open, release, read_iter, write_iter, poll, and ioctl.

## Control flow
Probe binds to `rpmsg-raw` and `rpmsg_chrdev` rpmsg services, allocates an endpoint device, reuses the rpmsg device default endpoint, and registers a cdev. Opening a non-default endpoint creates a new rpmsg endpoint; opening a default endpoint reuses the channel endpoint. Incoming rpmsg callbacks allocate an skb, append payload data, queue it, and wake readers. Reads block until data is queued or the endpoint disappears. Writes copy userspace data into a kernel buffer and call `rpmsg_sendto()` or `rpmsg_trysendto()`. Remove walks child endpoint devices and destroys them.

## Dependencies
The implementation depends on the rpmsg bus, endpoint operations, Linux cdev/device APIs, IDA allocation, skb queues, wait queues, poll, uaccess helpers, and UAPI ioctls from `<uapi/linux/rpmsg.h>`.

## Integration points
It integrates with `rpmsg_ctrl.c` through the exported create and destroy helpers. It integrates with the rpmsg core by registering `struct rpmsg_driver rpmsg_chrdev_driver` and using `rpmsg_class` for device nodes and sysfs attributes. Transport-specific send, poll, and flow-control behavior is delegated through endpoint ops.

## Risks
The device allows only one open per endpoint using `ept_lock` and `ept` state. Inbound callback allocation uses `GFP_ATOMIC`, so memory pressure can drop messages with `-ENOMEM`. Reads truncate messages to the user iov length and discard the remainder because the skb is freed after one read. `rpmsg_eptdev_poll()` calls `rpmsg_poll()` while holding `ept_lock`, so transport poll implementations must not create lock inversions. Default endpoints must not be destroyed by endpoint ioctl.

## Test and build signals
Build requires `CONFIG_RPMSG_CHAR` and rpmsg core. Runtime signals include `/dev/rpmsgN` nodes, sysfs `name`, `src`, and `dst` attributes, successful blocking and nonblocking reads/writes, correct `EPOLLIN`, `EPOLLOUT`, and `EPOLLPRI` behavior, and successful `RPMSG_DESTROY_EPT_IOCTL` for non-default endpoints.
