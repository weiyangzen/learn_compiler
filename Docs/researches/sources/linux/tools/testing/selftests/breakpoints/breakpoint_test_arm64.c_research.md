# Research: sources/linux/tools/testing/selftests/breakpoints/breakpoint_test_arm64.c

## Purpose
This arm64 selftest validates watchpoint behavior for different watched sizes, write sizes, and access offsets. It checks whether traps occur only when the written byte range overlaps the configured watchpoint.

## Important APIs/data structures
- Uses aligned global `var[96]` as the watched memory region.
- Helpers include `child`, `set_watchpoint`, `run_test`, `sigalrm`, and `main`.
- Uses `perf_event_open` with hardware breakpoint/watchpoint attributes and child process monitoring.
- Test parameters cover write size, watchpoint size, write offset, and watchpoint offset.

## Control flow
`main` iterates combinations of write and watchpoint sizes/offsets. `run_test` forks a child that writes to the selected location, sets a watchpoint on the child, waits for notification/trap behavior, and determines whether the result matches overlap expectations. An alarm handler prevents hangs.

## Dependencies
The test depends on arm64 hardware watchpoint support, perf breakpoint events, correct ptrace/wait semantics, and enough privileges/perf permissions to monitor child accesses.

## Integration points
It is built by the breakpoints Makefile for arm64/aarch64 and contributes architecture-specific watchpoint coverage to kselftest.

## Risks
- Hardware watchpoint granularity and alignment constraints can differ across CPUs.
- Virtualized environments may expose partial or no watchpoint support.
- Timeout handling prevents hangs but can turn slow systems into false failures.

## Test/build signals
Build signal is successful generation of `breakpoint_test_arm64`. Runtime signal is pass/fail output for all overlap combinations, with no alarm-triggered timeout.
