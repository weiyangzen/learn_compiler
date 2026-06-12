# Research: sources/linux/kernel/workqueue_internal.h

## Purpose
`workqueue_internal.h` provides internal workqueue definitions shared by `kernel/workqueue.c` and core kernel subsystems that need to identify current kworkers or interact with scheduler-facing workqueue hooks. It is intentionally not a general public workqueue API; the public interfaces come from `<linux/workqueue.h>`.

## Important APIs/Data Structures
- `struct worker` represents a workqueue worker, including idle/busy list linkage, current work identity, scheduled linked works, owning `worker_pool`, task pointer, worker ID, flags, debug description, and optional rescue workqueue.
- `current_wq_worker()` returns the current task's `struct worker` when running in task context with `PF_WQ_WORKER` set.
- Scheduler hooks declared here are implemented in `workqueue.c`: `wq_worker_running()`, `wq_worker_sleeping()`, `wq_worker_tick()`, and `wq_worker_last_func()`.
- The forward declaration `struct worker_pool` lets the worker point at its pool without exposing the pool layout in the header.

## Control Flow
`workqueue.c` allocates and initializes `struct worker` instances, attaches them to pools, and sets `PF_WQ_WORKER` while worker threads or rescuers are active. Scheduler code can then use the declared hooks to notify workqueue code when kworker tasks sleep, wake, or tick. `current_wq_worker()` is the common fast identity check used by workqueue code and other trusted kernel paths to determine whether `current` is a workqueue worker and retrieve its kthread data.

The `worker` fields track the transition between idle, scheduled, and busy states. While idle, `entry` links the worker on the pool idle list; while busy, `hentry` links it in the pool busy hash. `current_work`, `current_func`, `current_pwq`, timestamps, and color are populated while executing one work item, and `scheduled` holds work items assigned to that worker for ordered linked execution.

## Dependencies
- `<linux/workqueue.h>` supplies `struct work_struct`, `work_func_t`, `struct pool_workqueue`, `struct workqueue_struct`, and worker descriptor sizes.
- `<linux/kthread.h>` supplies `kthread_data()` and worker task expectations.
- `<linux/preempt.h>` supplies `in_task()` used by `current_wq_worker()`.
- The header depends on `PF_WQ_WORKER` being maintained by `workqueue.c` around worker execution.

## Integration Points
- Included by `kernel/workqueue.c` for the worker layout and scheduler hook definitions.
- Intended for scheduler code and closely related core subsystems that need to account for workqueue workers without depending on private implementation details from the full C file.
- Workqueue diagnostics use `worker->last_func`, `desc`, task pointer, current work fields, and rescuer state to report useful task identities.

## Risks
- `struct worker` fields have locking rules documented in `workqueue.c`, not in this header; users must obey those rules or risk races with pool locks, worker self-updates, attach mutex, or IRQ context reads.
- `current_wq_worker()` trusts `PF_WQ_WORKER` and `kthread_data(current)`; it must only be used where worker setup and teardown keep those values stable.
- The unioned idle and busy linkage means a worker cannot be on idle and busy lists simultaneously; misuse corrupts pool lists or hash tables.
- Rescuers do not have all normal worker state populated at every point, so scheduler hooks and diagnostics must check flags before dereferencing pool-related state.

## Test/Build Signals
- This header is built when workqueue internals or scheduler hooks reference it; mismatches are caught by compiling `kernel/workqueue.c` and scheduler users.
- Runtime consistency is largely enforced by `WARN_ON_ONCE()` checks in `workqueue.c` around worker idle/busy transitions, current work state, and rescuer paths.
- Correct behavior is indirectly signaled by stable kworker task naming, scheduler accounting, workqueue diagnostics, and absence of stalls or list corruption warnings.
