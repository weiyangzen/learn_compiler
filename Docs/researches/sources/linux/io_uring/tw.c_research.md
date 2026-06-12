# Research: sources/linux/io_uring/tw.c

## Purpose
Implements io_uring task_work scheduling and execution, including normal per-task work, local deferred-task-run work, fallback delayed work, batching, retry lists, and wakeup signaling.

## Important APIs/Data Structures
Public APIs include `io_fallback_req_func`, `io_handle_tw_list`, `tctx_task_work_run`, `tctx_task_work`, `io_req_local_work_add`, `io_req_normal_work_add`, `io_req_task_work_add_remote`, `io_move_task_work_from_local`, `io_run_local_work_locked`, and `io_run_local_work`. It uses `io_tw_state`, `io_tw_req`, per-ring llist fields, and per-task `task_list`.

## Control Flow
Normal work adds requests to the task's llist and schedules kernel `task_work`; local work adds to the ring llist, marks task-run flags, signals eventfd, and wakes the submitter when thresholds are reached. Execution reverses llist order, groups by context under `uring_lock`, invokes request task_work functions, flushes completions, and preserves overflow work in retry lists when capped. Fallback moves work to per-ring delayed work when task_work cannot be queued or the task is exiting.

## Dependencies
Depends on core completion helpers, tctx state, poll and rw task callbacks for indirect calls, eventfd signaling, wait thresholds from `wait.h`, and Linux task_work/llist primitives.

## Integration Points
Poll, read/write, timeout, uring_cmd, and cancellation code queue completions through this layer. `wait.c` invokes local/normal task_work while waiting for CQEs. SQPOLL drains task_work from the SQ thread loop.

## Risks
Lost wakeups and ordering bugs are high risk. The cmpxchg/wakeup pairing with CQ wait state, RCU rings pointer during resize, submitter-only local work, and fallback ref management must remain correct.

## Test/Build Signals
Build validates indirect-call targets and task_work APIs. Runtime signals include DEFER_TASKRUN rings, normal rings, SQPOLL task_work, eventfd notification, capped local work, task exit fallback, and cancellation while work is pending.
