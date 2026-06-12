# Research: sources/gcc/libgo/misc/cgo/testcarchive/testdata/main6.c

## Purpose
This harness verifies that using the Go CPU profiler from a C program linked against a c-archive does not crash.

## Important APIs/Data Structures
It uses `go_start_profile` and `go_stop_profile` from `libgo6.h` plus `gettimeofday` to implement a busy-wait window.

## Control Flow
The program records a start time, enables profiling, busy-waits for over 50ms so a 100Hz profiling signal should definitely fire, then stops profiling and exits cleanly.

## Dependencies
It depends on the archive-generated profiler entry points and a functioning interval-timer/signal environment.

## Integration Points
This tests that profiler signal setup works when the runtime is embedded under a C main rather than owning process startup.

## Risks
The busy-wait is intentionally crude but could become flaky on heavily throttled systems. Signal-based profiling is also one of the runtime features most likely to conflict with foreign code.

## Test/Build Signals
The main signal is successful `-buildmode=c-archive` linkage followed by the expected `PASS` or error-path behavior in the companion C harness.
