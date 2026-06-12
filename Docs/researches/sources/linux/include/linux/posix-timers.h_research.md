# Research: sources/linux/include/linux/posix-timers.h

## Purpose
Declares POSIX interval timer internals, CPU timer helpers, dynamic clock ID encoders, and timer reference helpers.

## Important APIs/data structures
Important types are `struct cpu_timer` and `struct k_itimer`. Helpers include `make_process_cpuclock()`, `make_thread_cpuclock()`, `fd_to_clockid()`, `clockid_to_fd()`, `clockid_aux_valid()`, CPU timer enqueue/dequeue/expires helpers, `posix_cputimers_init()`, signal delivery helpers, `run_posix_cpu_timers()`, exit hooks, `set_process_cpu_timer()`, `update_rlimit_cpu()`, and refcount helpers for timer sigqueues.

## Control flow
Clock IDs encode pid/fd and clock class. CPU timers are queued in timerqueue heads, expiry paths send queued signals, and `k_itimer` lifetime is protected by `rcuref` plus RCU freeing.

## Dependencies
The header depends on alarm timers, lists, mutexes, pid types, POSIX timer type containers, rcuref, spinlocks, timerqueue, hrtimer, and signal types under `CONFIG_POSIX_TIMERS`.

## Integration points
System calls, CPU accounting, signal delivery, rlimit CPU enforcement, alarm timers, hrtimers, and dynamic clocks rely on this contract.

## Risks
Disabled POSIX timer stubs remove most CPU timer behavior and return `-EINVAL` or false. Timer validity uses a tagged `it_signal` bit, so pointer handling must preserve alignment assumptions.

## Test/build signals
Build with `CONFIG_POSIX_TIMERS`, `CONFIG_POSIX_CPU_TIMERS_TASK_WORK`, and disabled variants. Tests should cover timer create/delete, CPU clock timers, signal overruns, nanosleep, and process exit cleanup.
