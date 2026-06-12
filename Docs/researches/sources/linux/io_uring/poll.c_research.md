# Research: sources/linux/io_uring/poll.c

## Purpose
Implements explicit `POLL_ADD`/`POLL_REMOVE` requests and internal async poll arming used to retry operations when a file is not immediately ready. It bridges VFS wait queues, io_uring task_work, cancellation, multishot completions, and NAPI wake tracking.

## Important APIs/Data Structures
`struct io_poll_update` stores poll-update requests. `struct io_poll_table` wraps `poll_table_struct` while arming wait queues. `struct io_poll` and `struct async_poll` are declared in `poll.h` and are attached to requests. Key entry points are `io_poll_add_prep`, `io_poll_add`, `io_poll_remove_prep`, `io_poll_remove`, `io_arm_apoll`, `io_arm_poll_handler`, `io_poll_cancel`, `io_poll_remove_all`, and `io_poll_task_func`.

## Control Flow
Prep parses event flags and update/removal metadata. Arming initializes poll state, calls `vfs_poll`, records one or two wait-queue entries, hashes cancellable requests, and may complete inline for edge-triggered ready events. Wake callbacks take ownership using `poll_refs`, stash masks, remove one-shot waiters, and queue task_work. Task_work rechecks events, posts multishot CQEs or reissues the original operation, removes wait queues, and completes or defers failures. Cancel paths find requests by user data or file/op filters, mark refs canceled, and kick task_work.

## Dependencies
Depends on Linux poll/wait-queue APIs, io_uring refs/task_work/completion helpers, `alloc_cache`, `napi`, `opdef`, `kbuf`, and `cancel` matching.

## Integration Points
Read/write and command paths call `io_arm_poll_handler` or `io_arm_apoll` for `-EAGAIN` retry. Cancellation and ring teardown call `io_poll_cancel`/`io_poll_remove_all`. Multishot read uses `io_poll_multishot_retry` from the header.

## Risks
This code is race-sensitive: ownership ref flags, double wait queues, `POLLFREE`, hash deletion, and task_work completion must remain ordered. Bugs can cause lost wakeups, use-after-free of wait queues, duplicate CQEs, or stuck multishot polls.

## Test/Build Signals
Compile must cover wait-queue callback signatures and indirect task_work calls. Runtime signals include poll add/remove/update, fd/op/user-data cancellation, multishot poll CQEs, poll on files with two wait queues, `POLLFREE`, and async read/write retries through poll.
