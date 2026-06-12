# Research: sources/linux/tools/testing/selftests/timers/inconsistency-check.c

## Purpose
Checks that repeated `clock_gettime` readings never move backward for supported clock ids.

## Important APIs/Data Structures
Uses `clockstring`, `in_order`, `consistency_test`, a fixed `CALLS_PER_LOOP` sample array, CLI options `-t` and `-c`, and kselftest helpers.

## Control Flow
Main selects clocks and runtime, skips unsupported clocks, and for each supported clock repeatedly samples 64 timestamps and searches adjacent pairs for backward movement. On inconsistency it dumps the sample window and fails.

## Dependencies
Depends on POSIX clocks, `include/vdso/time64.h`, and kselftest output helpers.

## Integration Points
Core timer suite program, also invoked by `change_skew` and `clocksource-switch` style meta-tests.

## Risks
Longer runtime improves confidence but increases wall time. Deprecated clock id 10 is explicitly skipped.

## Test/Build Signals
Build via timers Makefile. Runtime uses a kselftest plan over clock ids and returns fail on the first backward timestamp.
