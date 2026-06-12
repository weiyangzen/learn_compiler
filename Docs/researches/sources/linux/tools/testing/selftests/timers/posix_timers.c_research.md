# Research: sources/linux/tools/testing/selftests/timers/posix_timers.c

## Purpose
This kselftest executable exercises Linux interval timers and POSIX timers, including CPU-time timers, signal delivery, ignored-signal behavior, overrun accounting, timer deletion/rearming, SIGEV_NONE timers, timer_gettime progress, and restore-id creation semantics.

## Important APIs and Data Structures
Key helpers are `check_itimer()`, `check_timer_create()`, `check_timer_distribution()`, `check_sig_ign()`, `check_rearm()`, `check_delete()`, `check_sigev_none()`, `check_gettime()`, `check_overrun()`, and `check_timer_create_exact()`. `struct tmrsig` accumulates signal and overrun counts. Globals such as `done`, `ctd_thread`, `ctd_count`, and `ctd_failed` coordinate signal handlers and worker threads.

## Control Flow
`main()` prints a TAP header, chooses a 10- or 19-test plan based on `ksft_min_kernel_version(6, 13)`, then runs restore-ID, itimer, CPU timer, distribution, optional SIG_IGN, and overrun checks. Each check arms a timer, blocks or handles signals as needed, waits for elapsed time or handler state, deletes the timer, and reports through kselftest.

## Dependencies
It depends on libc timer APIs, raw syscalls for `timer_create`/`timer_delete`, `prctl(PR_TIMER_CREATE_RESTORE_IDS)`, pthreads, signals, `gettimeofday`, `clock_gettime`, and `kselftest.h`. It also uses vDSO time constants from `include/vdso/time64.h`.

## Integration Points
The file is a timers selftest binary built by the timers selftest Makefile. It validates kernel POSIX timer behavior seen by libc and direct syscalls and integrates with TAP reporting via kselftest.

## Risks
The checks are timing- and scheduler-sensitive; CPU timers can false-negative when unrelated threads consume CPU. Signal dispositions and masks are process-global, so ordering matters. Some expectations are version-gated for old kernels, and the exact timer-id check depends on a newer prctl interface.

## Test/Build Signals
Build requires pthread support and the selftest headers. Runtime success is a completed kselftest plan with pass results; supported skips include old-kernel signal-distribution behavior, missing restore-id prctl support, and skipped SIG_IGN tests on kernels before 6.13.
