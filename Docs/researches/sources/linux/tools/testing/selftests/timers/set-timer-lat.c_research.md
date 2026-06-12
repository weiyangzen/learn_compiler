# Research: sources/linux/tools/testing/selftests/timers/set-timer-lat.c

## Purpose
This test arms POSIX timers on supported clock ids in absolute/relative and periodic/one-shot modes, checking that timers do not fire early and that maximum observed latency stays below 40 ms.

## Important APIs and Data Structures
Key globals are `alarmcount`, `clock_id`, `start_time`, `max_latency_ns`, and `timer_fired_early`. Helpers include `clockstring()`, `timespec_sub()`, `sigalarm()`, `setup_timer()`, `check_timer_latency()`, `check_alarmcount()`, `do_timer()`, and `do_timer_oneshot()`.

## Control Flow
`main()` installs a `SIGRTMAX` handler and iterates clock ids up to `CLOCK_TAI`, skipping CPU-time, RAW, coarse, and deprecated hardware clocks. For each remaining clock it runs periodic absolute, periodic relative, one-shot absolute, and one-shot relative timers, then aggregates failures.

## Dependencies
It depends on POSIX timers, real-time signals, `select()` interruption for one-shot waits, `CLOCK_BOOTTIME`, alarm clocks when available, and `include/vdso/time64.h` constants.

## Integration Points
It integrates with the timers selftests as broad timer latency and correctness coverage for clock-specific timer backends.

## Risks
The 40 ms threshold can fail on overloaded, virtualized, or suspended systems. Alarm clocks can be unsupported without `CAP_WAKE_ALARM`, which the code treats as unsupported. The signal handler updates globals without locking because the test is single-threaded.

## Test/Build Signals
Success exits pass after printing `[OK]` lines for early-fire, latency, and one-shot count checks. Unsupported alarm clocks are reported as `[UNSUPPORTED]`; any early fire, excessive latency, wrong one-shot count, or timer setup error contributes to fail.
