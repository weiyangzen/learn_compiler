# Research: sources/linux/fs/fuse/dev_uring.c

## Purpose
`dev_uring.c` implements the optional FUSE transport over `IORING_OP_URING_CMD`. It lets userspace register per-CPU request buffers, receive FUSE requests through io-uring completions, commit replies, and fetch additional work without the classic `/dev/fuse` read/write loop.

## Important APIs and Data Structures
The main external APIs are `fuse_uring_enabled()`, `fuse_uring_cmd()`, `fuse_uring_queue_fuse_req()`, `fuse_uring_queue_bq_req()`, `fuse_uring_remove_pending_req()`, `fuse_uring_request_expired()`, `fuse_uring_abort_end_requests()`, `fuse_uring_stop_queues()`, and `fuse_uring_destruct()`. Runtime state is held in `struct fuse_ring`, `struct fuse_ring_queue`, and `struct fuse_ring_ent`. Entry states are `FRRS_COMMIT`, `FRRS_AVAILABLE`, `FRRS_FUSE_REQ`, `FRRS_USERSPACE`, `FRRS_TEARDOWN`, and `FRRS_RELEASED`.

## Control Flow
`fuse_uring_cmd()` validates SQE128 commands, connection state, and initialization, then dispatches register or commit-and-fetch commands. Registration creates the ring and queue, validates a two-iovec layout for headers and payload, allocates an entry, marks it cancelable, and puts it on the available queue. Once every queue has an available entry, `fiq->ops` switches to io-uring send operations. Request queueing chooses a queue based on `task_cpu()`, assigns a unique id, attaches an available entry or queues the request, and dispatches task work to copy data into userspace buffers. Commit-and-fetch finds the request by commit id, copies reply headers and payload back, ends the request, and immediately fetches another queued request for the same entry.

## Dependencies
The file depends on FUSE request and copy helpers from `dev.c`, io-uring command APIs, user iovec import, per-queue processing hashes, background throttling fields, waitqueues, delayed work, and trace-compatible request ids.

## Integration Points
`dev.c` exposes `.uring_cmd = fuse_uring_cmd` when configured and calls io-uring hooks for background queueing, pending removal, timeout detection, abort, and wait-for-stop. After all queues are ready, this file replaces the FUSE input queue operations with `fuse_io_uring_ops`.

## Risks
The entry state machine is the core risk. Cancellation can access entries directly, so teardown moves entries to `ent_released` instead of freeing immediately. Lock ordering avoids holding queue locks while ending requests or completing io-uring commands. Notifications and interrupt replies are not fully supported through io-uring and fall back or warn. Per-CPU queue selection can fail if a queue is missing.

## Test/Build Signals
Signals include builds with `CONFIG_FUSE_IO_URING`, module parameter `enable_uring`, registration with valid and invalid iovecs, all-queue readiness, foreground and background request delivery, commit id mismatch tests, cancellation/daemon-exit teardown, timeout detection, and fallback behavior when registration fails.
