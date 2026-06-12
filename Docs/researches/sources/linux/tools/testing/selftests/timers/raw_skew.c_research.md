# Research: sources/linux/tools/testing/selftests/timers/raw_skew.c

## Purpose
This test estimates drift between `CLOCK_MONOTONIC` and `CLOCK_MONOTONIC_RAW` and compares the measured parts-per-million skew with the kernel frequency adjustment reported by `adjtimex`.

## Important APIs and Data Structures
Important helpers include `shift_right()` for signed fixed-point scaling, `ts_to_nsec()`, `nsec_to_ts()`, `diff_timespec()`, and `get_monotonic_and_raw()`, which samples MONOTONIC/RAW with a minimal MONOTONIC bracketing window. `struct timex` snapshots supply `freq`, `offset`, and `tick` state.

## Control Flow
`main()` verifies RAW clock availability, samples `adjtimex` and the initial MONOTONIC/RAW delta, sleeps 120 seconds, samples again, calculates estimated ppm, calculates actual ppm from averaged fixed-point `tx.freq`, and fails if they differ by more than 1000 scaled units unless external clock adjustment is detected.

## Dependencies
It depends on `clock_gettime`, `adjtimex`, long-running wall-clock sleep, fixed time constants from `include/vdso/time64.h`, and kselftest exit helpers.

## Integration Points
It is part of the timers selftest suite and complements skew/change tests by validating that MONOTONIC slewing relative to RAW matches the kernel time discipline state.

## Risks
The two-minute sampling window is sensitive to NTP, manual time discipline changes, frequency changes, and `ADJ_OFFSET` in progress. It can skip rather than fail when `adjtimex` state changes during the run.

## Test/Build Signals
Success prints estimated and actual ppm followed by `[OK]` and exits through `ksft_exit_pass()`. Missing RAW clock or external clock adjustment causes error or skip messages; a stable large mismatch exits fail.
