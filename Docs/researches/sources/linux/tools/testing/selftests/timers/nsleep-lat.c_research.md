# Research: sources/linux/tools/testing/selftests/timers/nsleep-lat.c

## Purpose
Measures nanosleep wakeup latency for supported clocks against a 40 ms threshold.

## Important APIs/Data Structures
Uses `clockstring`, `timespec_add`, `timespec_sub`, `nanosleep_lat_test`, and skipped-clock constants.

## Control Flow
Main iterates clocks, schedules short absolute sleeps, measures wakeup delta beyond target, and fails clocks whose latency exceeds the threshold.

## Dependencies
Depends on POSIX clocks, realtime library, and stable scheduler latency.

## Integration Points
Timer suite latency companion to functional `nanosleep.c`.

## Risks
Threshold is intentionally broad but still environment-sensitive, especially under virtualization or heavy load.

## Test/Build Signals
Build via timers Makefile. Runtime kselftest output reports pass/fail/skip per clock.
