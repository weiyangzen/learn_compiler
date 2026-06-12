# Research: sources/linux/io_uring/io_uring.h

## Purpose
This header is the internal core contract for io_uring. It declares ring configuration/layout structures, common setup and enter flag masks, request/result helpers, CQ/SQ helper functions, task-work helpers, file acquisition APIs, request-cache helpers, locking helpers, and context work checks used across the subsystem.

## Important APIs/Data Structures
Important structures are `io_rings_layout`, `io_ctx_config`, `io_defer_entry`, and `io_wait_queue`. Public internal APIs include `io_prepare_config()`, `io_submit_sqes()`, `io_do_iopoll()`, `io_req_task_queue*()`, `io_req_task_complete()`, `io_req_post_cqe*()`, `io_post_aux_cqe()`, `io_add_aux_cqe()`, `io_file_get_normal()`, `io_file_get_fixed()`, `io_uring_ctx_get_file()`, `io_wq_submit_work()`, and `io_free_req()`. Inline helpers manipulate CQEs, request results, async data, files, submit locks, wakeups, SQ fullness, task refs, and cached request allocation.

## Control Flow
Consumers use the header by preparing requests, assigning results, queueing task work, posting CQEs, and recycling request objects through core helpers. CQ helpers first try cached CQ slots, post 16-byte or 32-byte CQEs, and fall back to overflow. SQ helpers compute fullness/entry counts from cached heads and user-visible tails. Completion helpers defer final CQE posting when batching is active.

## Dependencies
The header assumes `linux/io_uring_types.h`, UAPI io_uring definitions, wait queues, task work, file structs, request flags, and the core `io_ring_ctx`/`io_kiocb` layout. It is included by most io_uring operation files, so changes here have broad compile impact.

## Integration Points
It binds operation implementations to the core engine by exposing request state transitions and result setting. `opdef.c` handlers rely on these helpers for common completion semantics. `kbuf`, `net`, `msg_ring`, `notif`, `poll`, `rw`, and timeout code use the same request flags and CQ helpers.

## Risks
Inline helpers encode ordering, locking, and ABI assumptions. Incorrect CQ tail updates or missing lock assertions can corrupt completion ordering. `io_uring_alloc_async_data()` and request-cache helpers rely on flag discipline; stale async pointers or leaked file refs would cross operation boundaries. Flag masks define user-visible validation, so changing them can alter ABI behavior.

## Test/Build Signals
Build signals are widespread because this header is transitively compiled through the subsystem. Runtime signals include CQE flags/results, request reference behavior, lockdep assertions, wakeups through poll/CQ wait queues, and request cache refill/fallback behavior under allocation pressure.
