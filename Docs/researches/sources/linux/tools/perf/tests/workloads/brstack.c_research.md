# Research: sources/linux/tools/perf/tests/workloads/brstack.c

## Purpose
This workload creates a predictable stream of calls, returns, conditional branches, an unconditional loop branch, and an indirect call so perf branch-stack tests have stable branch behavior to sample.

## Important APIs/data structures
The file defines `BENCH_RUNS`, a volatile global `cnt`, small functions `brstack_bar()`, `brstack_foo()`, `brstack_bench()`, and the workload entry `brstack()`. Registration uses `DEFINE_WORKLOAD(brstack)`.

## Control flow
`brstack()` parses an optional loop count argument, then repeatedly increments `cnt` until it exceeds the limit. Each iteration calls `brstack_bench()`, which conditionally calls `brstack_foo()`, always calls `brstack_bar()`, and calls `brstack_foo()` through a function pointer.

## Dependencies
The workload depends only on `stdlib.h` for `atoi()` and perf's workload registration header. Its behavior relies on the compiler preserving visible function calls sufficiently for branch sampling.

## Integration points
Perf tests can run this workload as a target process for branch-stack collection and later inspect call/return/branch records around the named functions.

## Risks
Optimization and inlining could reduce the intended branch pattern unless build flags preserve the small functions as expected. The global counter is shared across the loop and branch condition, so changes to its increments affect total iteration behavior.

## Test/build signals
Build success confirms workload registration. Runtime completion should be quick with the default `999999` loop count or any numeric override passed as the first argument.
