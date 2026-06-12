# Research: sources/linux/tools/perf/tests/bp_signal.c

## Purpose
This test validates breakpoint overflow signal delivery, nested breakpoint signals, and resume-flag handling around instruction breakpoints and watchpoints.

## Important APIs and Data Structures
Global fds and counters track three perf breakpoint events and signal hits. `__event` creates disabled breakpoint/watchpoint events with async signal delivery. `sig_handler` and `sig_handler_2` count SIGIO and SIGUSR1 deliveries.

## Control flow
The test installs signal handlers, opens an execute breakpoint on `__test_function`, an execute breakpoint on `sig_handler`, and a watchpoint on `the_var`. It enables all, calls `test_function`, disables events, reads counts, closes fds, and checks exact expected counts.

## Dependencies
It depends on hardware breakpoint support, async perf event signaling, `fcntl` ownership/signal setup, and architecture support macro `BP_SIGNAL_IS_SUPPORTED`.

## Integration points
Registered as `DEFINE_SUITE("Breakpoint overflow signal handler", bp_signal)` in the perf test suite list.

## Risks
Signal recursion behavior is architecture and kernel sensitive. The x86_64 assembly path intentionally triggers breakpoint and watchpoint on one instruction; other architectures use a less precise C fallback. Permissions can prevent event creation.

## Test and Build Signals
Runtime signal is exact counts: breakpoint 1 once, handler breakpoint three times, watchpoint twice, and both overflow counters three.
