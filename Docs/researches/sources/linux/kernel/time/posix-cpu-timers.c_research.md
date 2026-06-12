# Research: sources/linux/kernel/time/posix-cpu-timers.c

## Purpose
This file implements POSIX CPU-time clocks and timers for process and thread CPU clocks. It backs negative CPU clock IDs plus `CLOCK_PROCESS_CPUTIME_ID` and `CLOCK_THREAD_CPUTIME_ID` by sampling task or thread-group CPU accounting, arming timerqueue-based CPU timers, delivering SIGEV notifications, enforcing CPU-related resource limits, and implementing CPU-clock `clock_nanosleep()`.

## Important APIs/data structures
Key exported entry points include `posix_cputimers_group_init()`, `update_rlimit_cpu()`, `thread_group_sample_cputime()`, `posix_cpu_timers_exit()`, `posix_cpu_timers_exit_group()`, `run_posix_cpu_timers()`, and `set_process_cpu_timer()`. The file exports three `k_clock` instances: `clock_posix_cpu`, `clock_process`, and `clock_thread`. Important state lives in `struct k_itimer::it.cpu`, `struct posix_cputimers`, `struct posix_cputimer_base`, per-task `task_struct::posix_cputimers`, thread-group `signal_struct::posix_cputimers`, and atomic group CPU accounting in `thread_group_cputimer`.

## Control flow
Clock IDs are validated through `pid_for_clock()`, which distinguishes per-thread and process clocks and restricts access to the current thread group. Sampling flows through `cpu_clock_sample()` for a task and `cpu_clock_sample_group()` for a thread group, with `thread_group_start_cputime()` enabling atomic group accounting when a timer needs it. Timer creation initializes `clock_posix_cpu` state and captures the target PID. Timer set/delete operations lock the target sighand, dequeue or arm the timerqueue node, and may return `TIMER_RETRY` if expiry is currently firing. Runtime expiry begins in `run_posix_cpu_timers()`, uses `fastpath_timer_check()` to avoid heavy locking, collects expired timers from thread and process queues under siglock, then drops siglock and fires each timer under its own lock. CPU-clock nanosleep constructs a stack `k_itimer`, arms it, sleeps current, and handles restart-block state on interruption.

## Dependencies
The implementation depends on scheduler CPU accounting (`task_cputime()`, `thread_group_cputime()`, `task_sched_runtime()`), signal delivery, timerqueue helpers, RCU PID lookup, `sighand->siglock`, `task_work` when `CONFIG_POSIX_CPU_TIMERS_TASK_WORK` is enabled, and tick dependency helpers from the NO_HZ code. It shares the `k_clock` contract from `posix-timers.h`.

## Integration points
`posix-timers.c` dispatches timer syscalls into this file via `clock_posix_cpu` and uses `timer_wait_running`/`TIMER_RETRY` semantics from here. `tick-sched.c` receives POSIX CPU timer dependencies through `tick_dep_set_task()` and `tick_dep_set_signal()`, preventing full-dynticks CPUs from losing the tick while CPU timers must elapse. `set_process_cpu_timer()` integrates legacy itimers and `RLIMIT_CPU`; thread timer checks also enforce `RLIMIT_RTTIME` and deadline overrun signaling.

## Risks
The highest risks are lock ordering and lifetime races between timer deletion, signal delivery, task exit, and task-work expiry. `firing`, `handling`, RCU, PID references, and retry loops are all there to prevent missed signals or use-after-free. Timer expiry caches must be recalculated correctly or the tick dependency may stay enabled too long or be cleared too early. CPU-time interval overrun math must avoid overflow while still advancing timers past `now`.

## Test/build signals
Build coverage depends on POSIX timers, CPU timers, task-work, PREEMPT_RT, SMP, and NO_HZ_FULL configurations. Runtime signals include POSIX CPU timer syscall behavior, `clock_gettime()` for CPU clocks, `clock_nanosleep()` restart behavior, `setitimer()`/`RLIMIT_CPU` signal delivery, and full-dynticks workloads with POSIX CPU timers armed.
