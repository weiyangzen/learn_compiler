# Research: sources/linux/fs/fuse/fuse_dev_i.h

## Purpose

`fuse_dev_i.h` is the private device-side interface for FUSE request transport. It defines request ID conventions, the copy state used while moving request payloads between kernel memory and userspace or pipes, helpers for safely reaching a `struct fuse_dev` and its connection from an open device file, and prototypes implemented by the FUSE device/request queue layer.

## Important APIs and data structures

- `FUSE_INT_REQ_BIT` marks interrupt request IDs as odd, while ordinary request IDs remain even.
- `FUSE_REQ_ID_STEP` advances unique request IDs by two to preserve the low interrupt bit.
- `fuse_dev_waitq` is the global waitqueue used when device installation or availability changes.
- `struct fuse_copy_state` tracks an in-progress copy: current request, iterator, pipe buffers, page, length, offset, copy direction, folio-move mode, io_uring mode, and ring copy accounting.
- `FUSE_DEV_FC_DISCONNECTED` is a sentinel stored in `fud->fc` after `/dev/fuse` release.
- `fuse_dev_fc_get()` uses acquire semantics to load `fud->fc` safely after mount/device installation.
- `fuse_file_to_fud()`, `__fuse_get_dev()`, and `fuse_get_dev()` map a device `struct file` to its `struct fuse_dev`.
- Queue/copy prototypes include `fuse_req_hash()`, `fuse_request_find()`, `fuse_dev_end_requests()`, `fuse_copy_init()`, `fuse_copy_finish()`, `fuse_copy_args()`, `fuse_copy_out_args()`, `fuse_dev_queue_forget()`, `fuse_dev_queue_interrupt()`, `fuse_remove_pending_req()`, and `fuse_request_expired()`.

## Control flow

Mount setup installs a `struct fuse_dev` onto a `struct fuse_conn`; device users later obtain it through the file's `private_data`. `fuse_dev_fc_get()` is intentionally lockless for the common path: the connection pointer is assigned once during mount and remains dereferenceable until device release, with explicit exceptions documented for put/fill-super races.

Request processing uses `fuse_req_hash()` and `fuse_request_find()` to locate in-flight requests by unique ID in the processing queue. When the device side reads requests, copy helpers initialize a `fuse_copy_state`, copy input arguments and optional pages to userspace, then finish the copy state. When userspace writes replies, output arguments are copied back through `fuse_copy_out_args()`.

FORGET and INTERRUPT delivery is device-specific but exposed through `fuse_dev_queue_forget()` and `fuse_dev_queue_interrupt()`, which enqueue work on a `struct fuse_iqueue`. Cleanup and abort flows can remove pending requests with `fuse_remove_pending_req()`, expire old requests with `fuse_request_expired()`, and finish lists of requests with `fuse_dev_end_requests()`.

## Dependencies

This header forward-declares FUSE request and queue structures from `fuse_i.h` rather than including the full header. It depends on Linux core types, `struct file`, `struct iov_iter`, `struct pipe_buffer`, `struct pipe_inode_info`, `struct page`, `struct list_head`, and `spinlock_t` through including translation units. `inode.c` includes this header for device installation and connection lookup; the actual device implementation includes it for queue and copy operations.

## Integration points

- `inode.c` uses `fuse_dev_fc_get()` during mount validation and `fuse_dev_alloc()`/`fuse_dev_install()` flows declared in `fuse_i.h`.
- The `/dev/fuse` file operations use the helpers to resolve device state, copy request data, and match replies by unique ID.
- `fuse_iqueue` callbacks in `fuse_i.h` delegate request, interrupt, and forget queueing to the functions declared here for the normal char-device transport.
- io_uring-aware fields in `struct fuse_copy_state` provide integration points for FUSE-over-uring paths.

## Risks

- The connection pointer has sentinel and lockless access rules; misuse in paths not covered by the documented lifetime assumptions can dereference `NULL` or `FUSE_DEV_FC_DISCONNECTED`.
- Request unique IDs rely on even/odd conventions; breaking `FUSE_REQ_ID_STEP` or interrupt-bit handling would confuse replies and interrupts.
- Copy state spans iterators, pages, pipes, and optional ring accounting, so partial-copy error paths must unwind without leaking pages or corrupting userspace-visible request framing.
- Queue removal and timeout checks operate under locks supplied by callers; mismatched locking can race request completion or abort.

## Test/build signals

- Build signals: users of this header must see compatible definitions for `struct fuse_dev`, `struct fuse_conn`, queues, requests, file, pipe, page, and iterator types.
- Device tests should cover read request framing, write reply matching, FORGET batching, interrupt delivery, request abort, device close disconnect, and reconnection rejection.
- Concurrency tests should stress mount racing with `/dev/fuse` close, request timeout/abort while userspace is copying data, and io_uring copy-state paths when enabled.
