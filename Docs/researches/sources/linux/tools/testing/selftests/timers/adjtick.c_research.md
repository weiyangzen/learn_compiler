# Research: sources/linux/tools/testing/selftests/timers/adjtick.c

## Purpose
Verifies that `ADJ_TICK` changes made through `adjtimex` produce the expected monotonic-vs-raw clock frequency drift.

## Important APIs/Data Structures
Uses conversion helpers, `get_monotonic_and_raw`, `get_ppm_drift`, `check_tick_adj`, `struct timex`, `ADJ_TICK`, `ADJ_FREQUENCY`, and kselftest exits.

## Control Flow
Main computes the system tick size, steps tick values across roughly plus/minus ten percent, applies each adjustment, sleeps to measure drift against `CLOCK_MONOTONIC_RAW`, compares estimated ppm with requested ppm, then resets tick/frequency state.

## Dependencies
Depends on privilege to call `adjtimex`, stable `CLOCK_MONOTONIC_RAW`, no conflicting NTP daemon, and `include/vdso/time64.h` constants.

## Integration Points
Part of timer selftests; it exercises global timekeeping adjustment behavior and must be treated as disruptive.

## Risks
This test changes system clock discipline and takes about 15 seconds per iteration. NTP or coarse clocksources can cause false failures or leave state altered if interrupted before reset.

## Test/Build Signals
Build via timers Makefile. Runtime signal is kselftest pass/fail after all tick adjustments and cleanup.
