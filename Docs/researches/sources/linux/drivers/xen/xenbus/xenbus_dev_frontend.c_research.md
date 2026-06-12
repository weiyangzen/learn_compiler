# Research: sources/linux/drivers/xen/xenbus/xenbus_dev_frontend.c

## Purpose
`xenbus_dev_frontend.c` provides the userspace-facing `/dev/xen/xenbus` miscdevice. It lets userspace send raw Xenstore protocol messages through the kernel Xenbus connection, receive replies, and create per-file-descriptor Xenstore watches.

## Important APIs and Data Structures
- `struct xenbus_file_priv` tracks one open file: transaction list, watch list, partial write buffer, reply queue, waitqueue, kref, and cleanup work.
- `struct xenbus_transaction_holder` records active transaction IDs and generation IDs.
- `struct read_buffer` stores queued reply bytes for reads.
- `struct watch_adapter` bridges kernel `xenbus_watch` callbacks to userspace watch-event messages.
- `xen_xenbus_fops` exports read/write/open/release/poll operations.
- `xenbus_dev_queue_reply()` is the callback used by Xenstore request completion to enqueue replies to this device.

## Control Flow
Open allocates per-file state if `xen_store_evtchn` is available. Writes accumulate a complete `xsd_sockmsg` plus body under `msgbuffer_mutex`. Watch/unwatch messages are handled locally by registering or unregistering `watch_adapter` objects and synthesizing `OK` replies. Other messages are sent through `xenbus_dev_request_and_reply()`; transaction start/end requests update the per-file transaction list when replies arrive. Reads consume queued `read_buffer` nodes under `reply_mutex`, blocking unless opened nonblocking. Poll reports readable when the queue is nonempty.

Watch callbacks package `XS_WATCH_EVENT` header plus path and caller token into the read queue. Release drops the file kref; final cleanup is scheduled on a workqueue to avoid deadlock if invoked from the xenbus thread, aborting open transactions, unregistering watches, and freeing queued replies.

## Dependencies
The file depends on Linux miscdevice, file operations, poll, userspace copy helpers, workqueues, mutexes, krefs, Xenstore message formats, and internal Xenbus request APIs from `xenbus.h`.

## Integration Points
It receives asynchronous request completions from `xenbus_comms.c` via `xenbus_dev_queue_reply()`. It registers watches through the same Xenbus watch infrastructure used by kernel drivers. The miscdevice is registered at device init when running in a Xen domain and exposes `xen_xenbus_fops` for xenfs or direct miscdevice access.

## Risks
The write path only serializes complete-message handling, so callers must obey the raw Xenstore protocol framing. Partial buffers are reset on oversized messages. Transaction generation IDs detect resumed/reinitialized Xenstore and convert stale committed transaction ends into `EAGAIN` or `OK` depending on request body. Reply queue allocation failures drop synthesized replies. Cleanup is asynchronous, so kref ownership must be correct to avoid use-after-free.

## Test and Build Signals
Runtime signals include `/dev/xen/xenbus` registration in Xen domains, successful blocking/nonblocking reads, poll readiness on replies/watch events, correct `XS_ERROR` replies for malformed watch or transaction messages, transaction cleanup on close, and watch events containing header, path, and token.
