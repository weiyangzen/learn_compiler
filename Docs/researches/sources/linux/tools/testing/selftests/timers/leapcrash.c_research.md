# Research: sources/linux/tools/testing/selftests/timers/leapcrash.c

## Purpose
Regression test for leap-second state cleanup paths that previously risked kernel crashes or stuck time state.

## Important APIs/Data Structures
Uses `clear_time_state`, signal handler cleanup, `adjtimex`, and kselftest exits.

## Control Flow
Main installs cleanup handlers, manipulates leap/NTP status through `adjtimex`, exercises the transition/cleanup sequence, then clears time state before exit.

## Dependencies
Depends on privilege for `adjtimex` and kernel leap-second timekeeping support.

## Integration Points
Part of the timer destructive/regression tests, narrower than `leap-a-day` but touching the same global state.

## Risks
Global time state changes can affect the host if cleanup is interrupted. `SIGKILL` cannot actually be caught despite handler registration attempts in related patterns.

## Test/Build Signals
Build via timers Makefile. Runtime signal is pass/fail exit after cleanup.
