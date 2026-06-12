# Research: sources/linux/tools/testing/selftests/timens/timer.c

## Purpose
Tests POSIX timer expiration against time namespace shifted monotonic and boottime clocks.

## Important APIs/Data Structures
Defines `run_test` using `timer_create`, `timer_settime`, `timer_gettime`, `timer_delete`, and namespace helper calls.

## Control Flow
Main creates and enters a time namespace, sets offsets, captures current time, then runs timer tests for supported clock ids. Each test arms an absolute timer and verifies expiration/remaining behavior under the shifted clock.

## Dependencies
Depends on `timens.h`, `log.h`, POSIX timers, realtime library, and namespace support.

## Integration Points
Built as `timer` in timens `TEST_GEN_PROGS`, complementing timerfd and nanosleep coverage.

## Risks
POSIX timers can be disabled by kernel config, in which case helper logic skips affected clocks. Timing tolerances may be sensitive to load.

## Test/Build Signals
Build through timens Makefile; runtime emits kselftest pass/fail.
