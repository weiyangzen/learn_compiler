# Research: sources/linux/kernel/time/itimer.c

## Purpose
`itimer.c` implements legacy interval timers exposed by `getitimer()`, `setitimer()`, and optionally `alarm()`. It covers `ITIMER_REAL` via an hrtimer and `ITIMER_VIRTUAL`/`ITIMER_PROF` via process CPU timers.

## Important APIs/Data Structures
The file works with `struct itimerspec64`, `struct cpu_itimer`, `signal_struct::real_timer`, `signal_struct::it_real_incr`, and per-signal CPU timer slots. Syscall entry points include `getitimer`, `setitimer`, compat variants using `old_itimerval32`, and optional `alarm`. Kernel-visible helpers include `posixtimer_rearm_itimer()`, `it_real_fn()`, and, under SELinux config, `clear_itimer()`.

## Control Flow
`do_getitimer()` dispatches by timer kind. `ITIMER_REAL` reads remaining hrtimer time under `sighand->siglock`; CPU timers call `get_cpu_itimer()`, sample thread-group CPU time, and compute remaining virtual/profiling time. Results are copied out in old timeval units.

`do_setitimer()` handles `ITIMER_REAL` by locking `siglock`, optionally collecting the previous value, canceling the real hrtimer safely, storing the interval, and starting a relative hrtimer if the new value is nonzero. If cancellation sees a running callback, it drops the lock, waits, and retries. CPU timers are delegated to `set_cpu_itimer()`, which updates process CPU timer expiration and interval state.

`it_real_fn()` sends `SIGALRM` to the thread-group leader and does not directly restart. Periodic `ITIMER_REAL` is rearmed later in `posixtimer_rearm_itimer()` during signal delivery, which prevents a rapid self-rearming denial-of-service pattern.

## Dependencies
The file depends on hrtimers, process CPU timer accounting, signal locking, syscall/uaccess helpers, timer tracepoints, compat time structures, and scheduler signal delivery.

## Integration Points
`signal_struct` stores timer state shared by processes in a thread group. `kill_pid_info()` delivers `SIGALRM`. CPU timer integration uses `thread_group_sample_cputime()` and `set_process_cpu_timer()`. POSIX signal delivery calls `posixtimer_rearm_itimer()` for periodic real timers.

## Risks
`siglock` must serialize hrtimer callback delivery, set/get operations, and signal state. The real timer cancellation retry loop is necessary to avoid deadlock with a running callback. Legacy timeval conversion truncates to microseconds and validates canonical ranges. CPU timers add `TICK_NSEC` to positive starts, affecting near-immediate expiry behavior.

## Test/Build Signals
Build guards include `CONFIG_COMPAT`, `CONFIG_ALPHA`, `CONFIG_SECURITY_SELINUX`, and `__ARCH_WANT_SYS_ALARM`. Runtime signals include correct `SIGALRM` delivery, periodic rearm only after signal dequeue, valid old/compat timeval copyout, and stable behavior when `setitimer()` races with expiry.
