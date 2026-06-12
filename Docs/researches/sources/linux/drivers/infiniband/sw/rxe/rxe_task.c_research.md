# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_task.c

## Purpose
`rxe_task.c` provides RXE's per-QP workqueue task wrapper. It schedules requester/responder style functions, prevents concurrent execution of the same task, supports rescheduling when work arrives during execution, and drains or disables tasks during QP state changes and cleanup.

## Important APIs/Data Structures
- Global `rxe_wq` is allocated by `rxe_alloc_wq()` and destroyed by `rxe_destroy_wq()`.
- `rxe_init_task()` initializes a `struct rxe_task` around a QP and function pointer.
- `rxe_sched_task()` schedules work if the task was idle.
- `rxe_disable_task()`, `rxe_enable_task()`, and `rxe_cleanup_task()` manage draining and invalidation.
- Internal task states are declared in `rxe_task.h`.

## Control Flow
Scheduling calls `__reserve_if_idle()` under the task lock, takes a QP reference, and queues work only when transitioning idle to busy. `do_task()` loops the task function until it returns nonzero or the iteration budget is exhausted. If more work arrives while busy, the state becomes ARMED and the loop continues. Draining moves the state to DRAINING and waits until pending work is done before marking DRAINED or INVALID.

## Dependencies
It depends on Linux workqueues, spinlocks, conditional rescheduling, QP pool ref helpers, and the iteration limit from RXE parameters.

## Integration Points
`rxe_qp.c` initializes send and receive tasks and disables/cleans them during reset and teardown. `rxe_verbs.c`, `rxe_recv.c`, timers, and SKB destructors schedule tasks when new send, receive, ACK, retry, or flow-control work appears.

## Risks
The task state machine protects against concurrent execution but is sensitive to missed transitions. QP refs must be acquired when scheduled and released exactly once when work exits. The iteration limit avoids CPU monopolization but requires correct rescheduling when work remains.

## Test/Build Signals
Tests should repeatedly schedule tasks from multiple contexts, schedule while busy, disable during running work, cleanup with pending work, and verify QP refs drain. Stress tests with high packet and WR rates should not show task schedule/done mismatches.
