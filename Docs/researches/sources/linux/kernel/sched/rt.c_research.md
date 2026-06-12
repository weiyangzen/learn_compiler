# Research: sources/linux/kernel/sched/rt.c

## Purpose

This file implements the real-time scheduler class for `SCHED_FIFO` and `SCHED_RR`. It manages RT priority queues, runtime throttling, optional RT group scheduling, SMP push/pull balancing, round-robin timeslices, sysctl controls, and scheduler class callbacks.

## Important APIs/Data Structures

- `sched_rr_timeslice`, `sysctl_sched_rt_period`, and `sysctl_sched_rt_runtime` hold global RT policy controls.
- `init_rt_rq()` initializes each `struct rt_rq` active priority array, overload state, pushable task list, and group bandwidth fields.
- `struct rt_bandwidth` helpers initialize, start, destroy, replenish, and validate RT runtime bandwidth.
- `struct rt_prio_array` stores FIFO lists per RT priority plus a bitmap for O(1) highest-priority lookup.
- `rt_rq->pushable_tasks`, root-domain `rto_mask`, `rto_count`, and `cpupri` support SMP RT migration.
- Enqueue/dequeue helpers include `enqueue_rt_entity()`, `dequeue_rt_entity()`, `enqueue_task_rt()`, and `dequeue_task_rt()`.
- Picking and switching helpers include `pick_next_rt_entity()`, `_pick_next_task_rt()`, `pick_task_rt()`, `set_next_task_rt()`, and `put_prev_task_rt()`.
- Balancing helpers include `find_lowest_rq()`, `push_rt_task()`, `pull_rt_task()`, and optional RT push IPI functions.
- `DEFINE_SCHED_CLASS(rt)` publishes the RT scheduler class callbacks.
- Group and sysctl controls include `sched_group_set_rt_runtime()`, `sched_group_set_rt_period()`, `sched_rt_can_attach()`, `sched_rt_handler()`, and `sched_rr_handler()`.

## Control Flow

RT tasks enqueue into a priority-indexed list. `__enqueue_rt_entity()` inserts an entity at the head or tail depending on enqueue flags, sets the priority bitmap, marks it on-rq, increments RT task counts, updates highest priority, starts group bandwidth if needed, and may mark the runqueue overloaded. Dequeue reverses those operations and removes pushable state. With group scheduling, enqueue/dequeue walks the sched-entity hierarchy and handles throttled or empty child RT runqueues.

When picking, `pick_task_rt()` checks whether RT work is runnable and `_pick_next_task_rt()` follows group queues until it reaches a task entity at the highest active priority. `set_next_task_rt()` records exec start, ends wait stats, removes the running task from pushable lists, updates RT PELT load when entering from another class, and queues push balancing. `put_prev_task_rt()` updates runtime and RT PELT, then re-adds a still-runnable migratable previous task to the pushable list.

Runtime accounting happens in `update_curr_rt()`. Under RT group scheduling it charges `delta_exec` to each RT runqueue in the hierarchy, checks `sched_rt_runtime_exceeded()`, throttles over-budget queues, and starts the replenishment timer. The period timer calls `do_sched_rt_period_timer()`, replenishes consumed runtime, unthrottles queues, and re-enqueues runnable RT queues.

SMP balancing tries to avoid CPUs with multiple RT tasks while lower-priority CPUs are available. Wakeup selection may use `find_lowest_rq()`. After scheduling, `push_rt_task()` migrates the highest-priority pushable non-running task to a lower-priority runqueue. `pull_rt_task()` scans overloaded runqueues and pulls a task that can preempt the local current priority. With `HAVE_RT_PUSH_IPI` and `sched_feat(RT_PUSH_IPI)`, overloaded CPUs can be asked through IRQ work to push their own tasks.

`task_tick_rt()` updates runtime, feeds PELT, runs the RT watchdog, and for `SCHED_RR` decrements the time slice. When the slice expires, it resets the slice and requeues the task behind peers at the same effective priority.

## Dependencies

The file includes `sched.h` and `pelt.h`. It depends on scheduler core runqueue locking, task groups, root domains, `cpupri`, cpumasks, hrtimers, sysctl, deadline scheduler validation, cpufreq utilization updates, utilization clamping, POSIX CPU timers, stop-machine CPU migration helpers, IRQ work, and feature flags from `features.h`.

## Integration Points

The scheduler core calls the RT class through `DEFINE_SCHED_CLASS(rt)` callbacks for enqueue, dequeue, wakeup preemption, task picking, balancing, CPU hotplug, ticks, priority changes, and class switches. PELT integration updates RT runqueue utilization through `update_rt_rq_load_avg()`. Sysctl exposes `/proc/sys/kernel/sched_rt_period_us`, `sched_rt_runtime_us`, and `sched_rr_timeslice_ms`. Cgroup RT bandwidth APIs expose per-task-group runtime and period controls. Root-domain CPU priority state integrates RT with SMP task placement.

## Risks

RT code is latency- and locking-sensitive. Push/pull balancing can drop and reacquire runqueue locks, so it must revalidate task affinity, migration-disabled state, and whether the task is still pushable. Runtime throttling must not starve boosted tasks or root kernel RT threads. Group runtime constraints must prevent child groups from exceeding parent or global bandwidth. Overload mask/count ordering relies on memory barriers. SCHED_RR requeueing must preserve FIFO semantics for equal-priority peers while not rotating singletons.

## Test/Build Signals

Build signals include `CONFIG_RT_GROUP_SCHED`, `HAVE_RT_PUSH_IPI`, `CONFIG_UCLAMP_TASK`, `CONFIG_POSIX_TIMERS`, `CONFIG_SCHED_CORE`, and `CONFIG_SYSCTL`. Runtime validation includes RT priority ordering tests, SCHED_FIFO non-timeslice behavior, SCHED_RR timeslice rotation, RT throttling and replenishment, cgroup RT bandwidth constraints, CPU hotplug with RT tasks, migration-disabled RT tasks, asymmetric capacity placement, and latency tests with and without `RT_PUSH_IPI` and `RT_RUNTIME_SHARE` scheduler features.
