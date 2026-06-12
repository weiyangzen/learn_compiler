# Research: sources/linux/tools/lib/perf/tests/main.c

## Purpose

`main.c` is the libperf test runner. It wires the individual cpumap, threadmap, evlist, and evsel tests into one executable entry point.

## Important APIs and Data Structures

It defines global `tests_failed` and `tests_verbose`, then calls the test functions declared in `tests.h`: `test_cpumap()`, `test_threadmap()`, `test_evlist()`, and `test_evsel()`. The `__T` macro from `internal/tests.h` records each test result.

## Control Flow

`main()` runs four named tests in sequence. Each call is wrapped so a zero return from the test body is treated as success. The process returns zero unconditionally after scheduling all tests, relying on the shared test infrastructure to track failures.

## Dependencies

The file depends on `internal/tests.h` for test macros and on local `tests.h` for test prototypes.

## Integration Points

This file is the top-level integration point for the listed libperf test sources. It also provides the shared counters that individual test files update through macros.

## Risks

Because `main()` returns zero directly, external harnesses may need to inspect test output or shared macro behavior rather than only the process status. The order means state leaked from earlier tests could affect later tests through globals.

## Test and Build Signals

A build signal is successful linkage with all four test object files and the internal test macro definitions. Runtime signals are the named test lines for cpumap, threadmap, evlist, and evsel, plus the final value of the shared failure counter.
