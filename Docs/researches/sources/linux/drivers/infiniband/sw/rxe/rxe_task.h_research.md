# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_task.h

## Purpose
`rxe_task.h` declares the task state values, `struct rxe_task`, and public task lifecycle APIs used to drive per-QP requester and responder work on the shared RXE workqueue.

## Important APIs/Data Structures
- Task states: IDLE, BUSY, ARMED, DRAINING, DRAINED, and INVALID.
- `struct rxe_task` stores work item, state, lock, QP pointer, function pointer, last return value, and schedule/done counters.
- APIs include `rxe_alloc_wq()`, `rxe_destroy_wq()`, `rxe_init_task()`, `rxe_cleanup_task()`, `rxe_sched_task()`, `rxe_disable_task()`, and `rxe_enable_task()`.

## Control Flow
Callers initialize a task with a QP and a function that returns zero while more work remains. They schedule it when queues or timers need progress, disable or drain it during QP reset/error transitions, and clean it during final QP teardown.

## Dependencies
The header depends on `struct work_struct`, `spinlock_t`, and `struct rxe_qp` visibility through RXE include order. Implementation is in `rxe_task.c`.

## Integration Points
`struct rxe_qp` embeds send and receive tasks. Requester/completer and responder functions are the task callbacks. Networking, verbs, and timer paths call `rxe_sched_task()` to trigger progress.

## Risks
The state enum values are ordered and implementation checks `state >= TASK_STATE_DRAINED`, so reordering would change behavior. The function pointer contract must be followed: zero means keep looping, nonzero means no immediate work.

## Test/Build Signals
Compile-time signals include all QP task embedding and initialization. Runtime tests should validate state transitions around QP reset, error, and cleanup under concurrent scheduling.
