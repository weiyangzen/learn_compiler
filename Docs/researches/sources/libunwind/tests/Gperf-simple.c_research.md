# Research: sources/libunwind/tests/Gperf-simple.c

## Purpose
Measures slow-path local unwinding cost based on repeated `unw_step()` loops over a controlled call depth.

## Important APIs/Data Structures
`unw_getcontext()`, `unw_init_local()`, `unw_step()`, `unw_set_caching_policy()`, `gettimeofday()`, `setrlimit()`.

## Control Flow
Builds a predictable recursion chain with sibling-call optimization defeated, times one unwind to compute per-frame step cost, and repeats the measurement many times. A separate `measure_init()` path times cold versus warm `unw_getcontext()` and `unw_init_local()` after cache/TLB flushing.

## Dependencies
Uses libunwind and standard timing/resource APIs.

## Integration Points
Built as `Gperf-simple` and listed under `noinst_PROGRAMS_cdep`; invoked by the `perf` target in `tests/Makefile.am`. `Lperf-simple.c` is the local-only wrapper.

## Risks
Results are intentionally noisy and machine-dependent; the benchmark is about regression tracking, not a stable contract. Compiler optimizations that shorten the call chain can invalidate the depth assumptions.

## Test/Build Signals
The `perf` target prints this benchmark under “Basic performance of generic libunwind”.
