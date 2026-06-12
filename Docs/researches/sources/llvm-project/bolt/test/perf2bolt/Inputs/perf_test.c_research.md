# Research: sources/llvm-project/bolt/test/perf2bolt/Inputs/perf_test.c

## Purpose
This input C program provides simple arithmetic functions for perf2bolt tests that need predictable call targets and execution paths.

## Important APIs and Data Structures
The APIs are `add`, `minus`, `multiple`, `divide`, and `main`. The data is ordinary integer arguments from `argc` and function return values.

## Control Flow
At runtime `main` calls the arithmetic helpers with command-line-derived values so sampling or profile conversion tests can observe direct call behavior.

## Dependencies
It depends only on standard C compilation and does not contain lit RUN lines because it is an `Inputs` fixture.

## Integration Points
It integrates with parent perf2bolt tests as a workload for generating or consuming profiling data.

## Risks
The file is intentionally simple; changing function names or call shape can invalidate parent tests that match symbols or call counts.

## Test/Build Signals
Signals come from parent tests compiling and profiling this file. This fixture itself has no standalone FileCheck expectations.
