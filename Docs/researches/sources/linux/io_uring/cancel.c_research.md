# Research: sources/linux/io_uring/cancel.c

## Purpose
`cancel.c` implements asynchronous and synchronous cancellation for io_uring requests across io-wq, poll, waitid, futex, timeout, deferred, iopoll, and uring-cmd state.

## Important APIs/Data Structures
`struct io_cancel` stores SQE-provided cancel criteria. `struct io_cancel_data` from `cancel.h` carries normalized match state. Key APIs are `io_async_cancel_prep()`, `io_async_cancel()`, `io_sync_cancel()`, `io_try_cancel()`, `io_cancel_req_match()`, `io_cancel_remove()`, `io_cancel_remove_all()`, `io_uring_try_cancel_requests()`, and `io_uring_cancel_generic()`.

## Control Flow
Prep validates cancel flags and optional fd/opcode filters. Async cancel builds criteria, resolves target file if requested, then attempts cancellation in current task io-wq, poll, waitid, futex, timeout, and finally other task contexts in the ring. Sync cancel imports a registration struct, optionally waits with a timeout while retrying `-EALREADY`, and drops/reacquires `uring_lock` around sleeping. Generic exit/exec cancellation loops until tracked inflight requests drain.

## Dependencies
The file depends on io-wq cancellation callbacks, fixed-file lookup, poll/timeout/waitid/futex/uring-cmd cancellation helpers, task context tracking, SQPOLL, io task work, and ring locking.

## Integration Points
Operation dispatch uses async cancel prep/issue. Ring teardown, task exit, exec, and SQPOLL shutdown call `io_uring_cancel_generic()` and `io_uring_try_cancel_requests()`. Other subsystems reuse `io_cancel_remove()` helpers for hlist-based cancellation.

## Risks
Cancellation races are the main risk: a request may move from pending to running to completion while criteria are evaluated. `cancel_seq` prevents double-counting under `ALL`/`ANY`. Linked timeout matching requires `timeout_lock`. Sync cancel must avoid deadlocks while sleeping and preserve fixed-file references across lock drops.

## Test/Build Signals
Runtime tests should cover user-data, fd, fixed-fd, opcode, any/all, timeout, and sync timeout cases. Exit/exec tests should verify no inflight leaks. Build signals include all optional cancellation backends compiling with their headers.
