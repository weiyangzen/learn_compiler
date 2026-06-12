# Research: sources/linux/fs/fuse/dev.c

## Purpose
`dev.c` implements the classic `/dev/fuse` transport and core request lifecycle. It allocates FUSE requests, queues them to userspace, copies request/reply data, handles notifications, aborts connections, exposes device ioctls, and registers the FUSE misc device.

## Important APIs and Data Structures
Important APIs include `fuse_simple_background()`, `__fuse_simple_request()`, `fuse_request_end()`, `fuse_dev_queue_forget()`, `fuse_dev_queue_interrupt()`, `fuse_dev_end_requests()`, `fuse_abort_conn()`, `fuse_wait_aborted()`, `fuse_dev_release()`, and the exported `fuse_dev_operations`. Core data structures are `struct fuse_req`, `struct fuse_iqueue`, `struct fuse_pqueue`, `struct fuse_copy_state`, `struct fuse_dev`, and request flag bits such as `FR_PENDING`, `FR_SENT`, `FR_BACKGROUND`, `FR_WAITING`, `FR_LOCKED`, and `FR_URING`.

## Control Flow
Synchronous requests are allocated by `fuse_get_req()`, populated with credentials and args, queued by `fuse_send_one()`, and waited on by `request_wait_answer()`. Background requests enter `fc->bg_queue`, respect `max_background`, and are flushed into the input queue. `/dev/fuse` reads call `fuse_dev_do_read()`, which prioritizes interrupts, forgets, then pending requests, copies request headers and args to userspace, and moves reply-needed requests to a processing hash. Writes call `fuse_dev_do_write()`, parse `fuse_out_header`, handle unsolicited notifications when `unique == 0`, find the matching request, copy output args, and end the request. Abort paths disconnect queues, drain pending/processing/background requests, wake waiters, and coordinate with io-uring abort support.

## Dependencies
The file depends on FUSE internal headers, io-uring shims, miscdevice registration, poll/fasync, pipe/splice helpers, folio and page-cache APIs, user-copy iterators, scheduler waitqueues, and tracepoints.

## Integration Points
Filesystem operations throughout FUSE submit requests through these helpers. `cuse.c` reuses `fuse_dev_operations`. `backing.c` is reached through passthrough ioctls. `dev_uring.c` can replace `fiq->ops->send_req` after ring registration while still sharing request completion and copying helpers.

## Risks
The request flag/refcount state machine is highly concurrency-sensitive. Copy paths deliberately lock requests around user access to coordinate aborts. Notification handling modifies inode cache and dentry state under `fc->killsb`. Timeout checks assume queue ordering by creation time. Background throttling must stay consistent across classic and io-uring transports.

## Test/Build Signals
Signals include FUSE mount I/O, daemon read/write protocol tests, splice read/write tests, interrupt and signal handling, forget batching, notifications (`INVAL_*`, `STORE`, `RETRIEVE`, `RESEND`, `PRUNE`), abort and daemon-death tests, ioctl clone/backing/sync-init coverage, and miscdevice registration.
