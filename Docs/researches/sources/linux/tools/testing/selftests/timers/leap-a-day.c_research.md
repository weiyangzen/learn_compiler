# Research: sources/linux/tools/testing/selftests/timers/leap-a-day.c

## Purpose
Stress-tests leap-second insertion behavior and related hrtimer behavior, optionally advancing system time near midnight for repeated transitions.

## Important APIs/Data Structures
Uses `adjtimex`, `settimeofday`, POSIX timers, signal handlers, `CLOCK_TAI`, `clear_time_state`, `sigalarm`, and `test_hrtimer_failure`.

## Control Flow
Main parses iteration/time options, clears time state, schedules leap insertion, optionally sets wall time near the leap boundary, arms a timer, checks NTP state during the leap, tests hrtimer expiration, and repeats for the requested iterations before cleanup.

## Dependencies
Depends on privilege to adjust system time/NTP state, support for leap-second flags, optional `CLOCK_TAI`, and realtime timers.

## Integration Points
Destructive extended timer test for kernel leap-second state machine behavior.

## Risks
It intentionally changes global wall time and NTP state, which can disrupt applications. Cleanup handlers attempt to clear state but cannot catch every termination path.

## Test/Build Signals
Build via timers Makefile. Runtime signal is absence of recorded `error_found` and final kselftest pass/fail.
