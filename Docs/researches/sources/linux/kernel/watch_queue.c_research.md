# Research: sources/linux/kernel/watch_queue.c

## Purpose

`watch_queue.c` implements the kernel watch queue notification mechanism backed by pipes. It allocates fixed-size notification slots, posts notifications from watched objects into a pipe, filters notifications by type/subtype/info fields, and manages the lifetime of watch queues and object watches under RCU.

## Important APIs and Data Structures

- `struct watch_queue` is the pipe-attached queue containing the pipe pointer, lock, watch list, notification pages, free-slot bitmap, and optional RCU-protected `struct watch_filter`.
- `struct watch` links one watched object to one queue through both the object's `struct watch_list` and the queue's `watches` list, with credentials, ID matching, and refcounted lifetime.
- `struct watch_filter` and `struct watch_type_filter` encode accepted notification types, subtype bits, and masked `info` comparisons.
- `watch_queue_set_size()` preallocates notification pages, sizes the pipe ring, accounts pipe buffers, and initializes the free-note bitmap.
- `watch_queue_set_filter()` copies a user filter, validates it, compacts known watch types into an internal filter, and installs it with RCU replacement.
- `__post_watch_notification()` walks a `watch_list`, applies watch ID matching, filter checks, LSM notification permission checks, and posts matching records to each queue.
- `add_watch_to_object()`, `remove_watch_from_object()`, `watch_queue_clear()`, `get_watch_queue()`, `put_watch_queue()`, and `watch_queue_init()` are the core exported queue/watch management entry points.

## Control Flow

Pipe setup calls `watch_queue_init()` to allocate and attach a queue, then `watch_queue_set_size()` to allocate note storage and configure the pipe ring. `watch_queue_set_size()` charges pages to the pipe user, rejects invalid note counts, resizes the pipe, allocates pages, marks each page with its note base index, and fills the bitmap to indicate all slots are free.

Notification producers call `__post_watch_notification()` while holding the RCU read lock. The function iterates `wlist->watchers`, selects watches whose `id` matches the caller-supplied ID, rewrites `WATCH_INFO_ID`, consults the queue filter if present, asks `security_post_notification()` for permission, then locks the queue with `lock_wqueue()` before calling `post_one_notification()`. Posting takes the pipe read-wait lock, rejects full pipes or exhausted note slots by marking the previous buffer with `PIPE_BUF_FLAG_LOSS`, copies the notification into a preallocated page slot, publishes a pipe buffer with `smp_store_release(&pipe->head, ...)`, clears the slot bit, wakes readers, and sends async `SIGIO`.

Watch insertion uses `add_watch_to_object()`: under RCU it locks the queue, then the object watch list, checks for duplicate `(queue, id)` watches, enforces a per-user limit via `RLIMIT_NOFILE`, takes queue/watch references, and links into both lists. Removal can come from the object side through `remove_watch_from_object()` or the queue/pipe side through `watch_queue_clear()`. Both paths carefully unlink list nodes with RCU, send a meta removal notification when appropriate, call object-specific `release_watch()` callbacks outside locks when needed, and release references after grace-period-safe teardown.

## Dependencies

This file depends on pipe internals (`struct pipe_inode_info`, pipe rings, buffer ops, pipe accounting, wait queues, fasync), RCU primitives, spinlocks, krefs, bitmaps, page allocation and mapping, user-copy helpers, credentials and per-user counters, `security_post_notification()`, and watch queue definitions from `linux/watch_queue.h`.

## Integration Points

The pipe subsystem owns queue attachment and buffer release. Watch producers use `struct watch_list` and `__post_watch_notification()` to fan events out to interested queues. User-facing pipe ioctls or setup paths provide queue sizing and filter installation through `watch_queue_set_size()` and `watch_queue_set_filter()`. LSM hooks can veto notification delivery, and watched object owners provide `release_watch()` callbacks for object-specific cleanup.

## Risks

The file relies on strict lock ordering across queue locks, pipe wait locks, object watch-list locks, and RCU. `watch_queue_clear()` intentionally drops the queue lock before taking an object list lock to avoid deadlock with opposite-direction removals. Lost-notification handling mutates the previous pipe buffer, so callers must tolerate `PIPE_BUF_FLAG_LOSS` instead of a delivered record. Slot lifetime depends on `watch_queue_pipe_buf_release()` reconstructing the bitmap bit from pipe buffer page/offset/length; corrupt lengths or nonstandard buffer handling would leak or double-free slots. Filter validation must reject `WATCH_INFO_LENGTH` masks and invalid user data because length bits control record copying.

## Test and Build Signals

Build coverage requires watch queue support and pipe/watch queue headers. Useful runtime signals include successful queue sizing from 1 to the 512-note hard limit, rejection of invalid filters, correct delivery of filtered and unfiltered notifications, `PIPE_BUF_FLAG_LOSS` when the pipe is full or slots are exhausted, removal meta notifications on object or queue teardown, no RCU/list debug splats during concurrent add/remove/post/pipe close, and stable pipe buffer accounting after repeated queue creation and destruction.
