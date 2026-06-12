# Research: sources/linux/kernel/sched/stop_task.c

## Purpose
`stop_task.c` defines the scheduler class for per-CPU stop tasks. Stop tasks are special highest-priority scheduler entities used by stop-machine and CPU-control paths; they preempt every other class and are not meant to migrate, yield, or be entered through ordinary policy changes.

## Important APIs/Data Structures
The file defines the `stop_sched_class` instance with `DEFINE_SCHED_CLASS(stop)`. Its callbacks include `enqueue_task_stop()`, `dequeue_task_stop()`, `yield_task_stop()`, `wakeup_preempt_stop()`, `pick_task_stop()`, `put_prev_task_stop()`, `set_next_task_stop()`, `balance_stop()`, `select_task_rq_stop()`, `set_cpus_allowed_common`, `task_tick_stop()`, `prio_changed_stop()`, `switching_to_stop()`, and `update_curr_stop()`.

The implementation uses `struct rq`, `struct task_struct`, `struct rq_flags`, `rq->stop`, `sched_stop_runnable()`, `add_nr_running()`, `sub_nr_running()`, `rq_clock_task()`, and `update_curr_common()`.

## Control Flow
When a stop task is queued, `enqueue_task_stop()` increments the runqueue's runnable count. `pick_task_stop()` returns `rq->stop` only when `sched_stop_runnable(rq)` says the stop task exists and is queued; otherwise it returns `NULL` so lower classes can be considered. `set_next_task_stop()` records the task execution start time from the runqueue task clock. When the stop task leaves the runqueue, `dequeue_task_stop()` decrements runnable count and returns true.

Most other callbacks encode invariants. Stop tasks never migrate, so `select_task_rq_stop()` returns `task_cpu(p)`. They never yield and cannot be switched into through normal policy changes, so `yield_task_stop()` and `switching_to_stop()` call `BUG()`. Priority changes that actually change priority also call `BUG()`. Wakeup preemption and ticks are effectively no-ops because this class is already the top class and has no time-slice policy.

## Dependencies
The file includes `sched.h` for the scheduler class contract, runqueue helpers, stop-runnable predicate, clock helpers, and common CPU-affinity callback. It also depends on stop-machine users creating and managing the per-CPU stop task referenced by `rq->stop`.

## Integration Points
The class is placed in the scheduler class linker section and participates in class iteration above deadline, RT, fair, and idle classes. It integrates with stop-machine and CPU migration/hotplug mechanisms that need a per-CPU task capable of preempting normal scheduler activity. Its enqueue/dequeue helpers update generic runqueue runnable counts, so stop tasks still affect global scheduler accounting.

## Risks
This class relies on strict invariants: stop tasks must not be migrated, yield, or have their priority/policy changed through ordinary paths. Violating these assumptions triggers `BUG()` and can crash the kernel. Because the class sits at the top of scheduler priority, accidental queuing or failure to dequeue a stop task can starve the system. Empty tick and update callbacks are correct only because stop work is special and short-lived.

## Test/Build Signals
Build signals are normal scheduler builds that include the stop class through `sched.h` and linker-ordered scheduler class sections. Runtime signals include successful stop-machine operations, CPU hotplug/migration stop work, no unexpected `BUG()` from yield/switch/priority callbacks, and correct runnable count transitions when stop tasks enqueue and dequeue.
