# Research: sources/linux/drivers/hv/hv_utils_transport.c

## Purpose
`hv_utils_transport.c` provides a shared kernel-to-userspace transport abstraction for Hyper-V utility daemons. It supports legacy connector netlink and a misc character device, serializes one outgoing message at a time for chardev mode, handles transport switching/reset, and coordinates safe destruction while a device file is open.

## Important APIs/Data Structures
- `hvt_list` and `hvt_list_lock` track transports for connector callbacks.
- `hvt_reset()` frees pending outgoing messages and invokes the service reset callback.
- File operations `hvt_op_read()`, `hvt_op_write()`, `hvt_op_poll()`, `hvt_op_open()`, and `hvt_op_release()` implement the misc device interface.
- `hvt_cn_callback()` dispatches connector netlink messages by connector ID.
- `hvutil_transport_send()` sends a kernel message to userspace over netlink or chardev.
- `hvutil_transport_init()` allocates/registers the transport and optional connector callback.
- `hvutil_transport_destroy()` marks the transport destroyed, wakes waiters, unregisters connector/misc state, and waits for chardev release when necessary.

## Control Flow
Initialization allocates `struct hvutil_transport`, fills connector IDs and file operations, initializes locks/completions/wait queues, links the transport into `hvt_list`, registers a misc device, and optionally registers a connector callback.

Opening the char device transitions INIT or NETLINK mode to CHARDEV. Switching from NETLINK to CHARDEV issues a reset so the service drops any pending transaction state. Reads block until an outgoing kernel message is available or the mode changes; a successful read copies the message to userspace, frees it, and invokes an optional `on_read` callback. Writes copy userspace input and call the service `on_msg` handler.

Netlink messages locate the matching transport by connector ID. If the transport is INIT, it switches to NETLINK mode; messages are delivered only while in NETLINK mode.

Destroy marks the transport as DESTROY, wakes readers, removes it from the global list, unregisters connector callback, waits for an open chardev to release, then deregisters the misc device and frees memory.

## Dependencies
The file depends on Linux misc devices, connector netlink, wait queues, poll, user-copy helpers, mutexes, spinlocks, and service callbacks declared in `hv_utils_transport.h`.

## Integration Points
`hv_kvp.c` and `hv_snapshot.c` create transports for `vmbus/hv_kvp` and `vmbus/hv_vss`. Their callbacks handle daemon messages, reset events, and message-read completion that resumes VMBus channel polling.

## Risks
Mode transitions are concurrency-sensitive. A pending chardev message blocks another send with `-EFAULT`, which services must treat as daemon failure. Reset callbacks can complete or fail active host transactions, so they must be called under controlled mode changes. Destroy must avoid freeing transport memory while file operations are still active.

## Test/Build Signals
Signals include misc device nodes, poll/read/write behavior, connector fallback behavior, switching from netlink to chardev with reset, blocked reads waking on destroy, `-EBUSY` for multiple chardev opens, and KVP/VSS daemon recovery after close/reopen.
