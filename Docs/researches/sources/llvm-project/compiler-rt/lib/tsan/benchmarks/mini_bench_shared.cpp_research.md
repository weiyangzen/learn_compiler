# Research: sources/llvm-project/compiler-rt/lib/tsan/benchmarks/mini_bench_shared.cpp

## Purpose
Mini-benchmark for TSan overhead on shared read-only memory access.

## Important APIs/Data Structures
`len`, global array `a`, `Run`, `Thread`, and `main` define the workload.

## Control Flow
The program initializes one shared array, then all worker threads repeatedly read and validate the same entries.

## Dependencies
Depends on pthreads/libc and a compiler that can build the benchmark with or without `-fsanitize=thread`.

## Integration Points
Exercises TSan read instrumentation and shared shadow state without writes after initialization.

## Risks
Abort indicates unexpected data corruption; benchmark cost is sensitive to cache sharing and array size.

## Test/Build Signals
Build/run signal is completion with no abort and elapsed time under native versus TSan builds.
