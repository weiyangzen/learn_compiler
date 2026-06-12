# Research: sources/linux/tools/lib/perf/include/internal/tests.h

## Purpose
Defines lightweight macros and helpers for libperf's internal C test binaries.

## Important APIs/Data Structures
Declares external `tests_failed` and `tests_verbose`. Defines `get_verbose`, `__T_START`, `__T_END`, `__T`, and `__T_VERBOSE`.

## Control Flow
`get_verbose` parses `-v` with `getopt`, then resets `optind`. `__T_START` initializes verbosity and failure count and prints a running banner. `__T` checks a condition, reports file/line/text on failure, increments failure count, and returns `-1`. `__T_END` prints OK or FAILED status. `__T_VERBOSE` lazily emits verbose diagnostics after the first verbose request.

## Dependencies
Uses stdio and unistd/getopt. Test binaries must define the extern globals.

## Integration Points
Used by tests built by the libperf Makefile's `make-tests` and `tests` targets.

## Risks
`__T` returns from the current function, so macro use assumes an int-returning test function. Global verbosity/failure state is not thread-safe. `get_verbose` only recognizes `-v`.

## Test/Build Signals
The signal is successful static and shared test execution through the Makefile. Meta-tests can cover verbose parsing, failure reporting, and `optind` reset across multiple test files.
