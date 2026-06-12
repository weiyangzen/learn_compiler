# Research: sources/linux/tools/lib/perf/tests/tests.h

## Purpose

`tests.h` is the local declaration header for libperf's test executable. It lets `main.c` call the individual test units without exposing those functions through public libperf headers.

## Important APIs and Data Structures

The header declares four functions: `test_cpumap()`, `test_threadmap()`, `test_evlist()`, and `test_evsel()`. Each receives `argc` and `argv` and returns an integer status.

## Control Flow

There is no runtime flow in the header. The include guard prevents duplicate declarations, and `main.c` sequences the declared tests.

## Dependencies

The header has no external includes. It relies only on standard C function declaration syntax and the including file's ability to provide `argc` and `argv` values.

## Integration Points

Every listed libperf test implementation includes this header, and `main.c` uses it as the shared contract for test entry points.

## Risks

The declarations must stay synchronized with the implementations. Adding a new test requires updating this header and `main.c`; otherwise the test will not be linked into the runner.

## Test and Build Signals

A successful build of the test binary confirms the prototypes match the implementation signatures. Runtime signals come from `main.c` being able to call all four declared tests.
