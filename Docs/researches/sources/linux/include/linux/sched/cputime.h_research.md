# Research: sources/linux/include/linux/sched/cputime.h

## Purpose
Declares and inlines task and thread-group CPU time accounting helpers for user, system, guest, scaled, and runtime counters.

## Important APIs/Data Structures
Important APIs include `task_cputime()`, `task_gtime()`, `task_cputime_scaled()`, `task_cputime_adjusted()`, `thread_group_cputime_adjusted()`, `cputime_adjust()`, `thread_group_cputime()`, `thread_group_sample_cputime()`, `get_running_cputimer()`, `account_group_user_time()`, `account_group_system_time()`, `account_group_exec_runtime()`, `prev_cputime_init()`, `task_sched_runtime()`, and paravirt steal-clock hooks.

## Control Flow
Generic virtual CPU accounting may call external implementations; otherwise helpers read fields directly from `task_struct`. Thread-group accounting checks whether POSIX CPU timers are active and whether `sighand` remains valid before atomically adding time to `signal->cputimer`. Adjust helpers preserve monotonic user/system values.

## Dependencies
Includes static-call types and `linux/sched/signal.h`. Configuration gates include virtual CPU accounting, scaled cputime, POSIX timers, paravirtualization, and generic PV steal clock.

## Integration Points
Used by scheduler ticks, process accounting, POSIX CPU timers, `/proc`, taskstats, and virtualization steal-time accounting.

## Risks
Accounting after signal teardown can desynchronize timers; this header guards that with `!tsk->sighand`. Mixing raw and adjusted cputime can expose non-monotonic values. Paravirt static-call wiring must match architecture support.

## Test/Build Signals
Build with POSIX_TIMERS, VIRT_CPU_ACCOUNTING, ARCH_HAS_SCALED_CPUTIME, and PARAVIRT combinations. Runtime signals include CPU timer expiry, `/proc` cputime monotonicity, and steal-time accounting validation.
