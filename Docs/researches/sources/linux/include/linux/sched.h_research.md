# Research: sources/linux/include/linux/sched.h

## Purpose
Provides the central scheduler header: task states, `struct task_struct`, scheduling entity definitions, wake/sleep APIs, affinity APIs, preemption/migration helpers, and task flag definitions.

## Important APIs/Data Structures
Important definitions include `TASK_*` and `EXIT_*` state bits, `set_current_state()`, `__set_current_state()`, `set_special_state()`, `schedule()`, `schedule_timeout*()`, `io_schedule*()`, `struct sched_entity`, `struct sched_rt_entity`, `struct sched_dl_entity`, `struct task_struct`, PF/PFA flags, affinity functions such as `set_cpus_allowed_ptr()`, scheduler policy APIs such as `sched_setscheduler()`/`sched_setattr()`, wake APIs such as `wake_up_process()`/`wake_up_new_task()`, thread flag helpers, `cond_resched()` wrappers, and migration disable/enable helpers.

## Control Flow
Sleep control is centered on storing a task state, testing a condition, then calling `schedule()`; `set_current_state()` provides the memory barrier needed against wakeups, while `set_special_state()` serializes unusual states through `pi_lock`. Wake paths test state masks and drive tasks back to `TASK_RUNNING`. `task_struct` embeds CFS, RT, deadline, and optionally sched-ext entities so scheduler classes can operate through one task object. Later helpers manage CPU affinity, command names, thread flags, conditional rescheduling, proxy execution state, and migration disable counters.

## Dependencies
Pulls in core architecture and kernel types: current task access, preemption, cpumasks, thread_info, locks, hrtimers, signals, MM task types, restart blocks, rseq, tracepoints, generated runqueue offsets, and `linux/sched/ext.h`.

## Integration Points
Nearly every scheduler, process, signal, memory-management, and driver path includes this header or a forwarding sched subheader. It integrates with `/proc` task state reporting, tracepoints, wake queues, CPU hotplug, cpusets, RT mutex priority inheritance, cgroup scheduling, and architecture task/thread definitions.

## Risks
State transitions are barrier-sensitive; using `__set_current_state()` where `set_current_state()` is required can lose wakeups. `task_struct` layout is configuration-heavy and performance-sensitive. Affinity and migration helpers must respect cpuset, deadline bandwidth, and migration-disabled state. PF/PFA bits are shared global ABI-like state and should not be repurposed casually.

## Test/Build Signals
Build coverage must include major scheduler configs: PREEMPT_RT, SMP, cgroups, deadline, RT mutexes, sched-ext, core scheduling, and migration-disabled paths. Runtime signals include scheduler selftests, lockdep, wakeup/sleep stress, affinity tests, and tracepoint/proc task-state validation.
