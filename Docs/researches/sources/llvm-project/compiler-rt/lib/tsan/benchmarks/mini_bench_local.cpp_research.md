# Research: sources/llvm-project/compiler-rt/lib/tsan/benchmarks/mini_bench_local.cpp

## Purpose
Mini-benchmark for TSan overhead on non-shared per-thread memory writes.

## Important APIs/Data Structures
`len`, global array `a`, `Run`, `Thread`, and `main` define the workload.

## Control Flow
The program allocates `n_threads * len` integers, starts worker threads, and each repeatedly writes only its own slice of the array.

## Dependencies
Depends on pthreads/libc and a compiler that can build the benchmark with or without `-fsanitize=thread`.

## Integration Points
Exercises TSan write instrumentation and thread creation/join behavior without intentional sharing races.

## Risks
Large defaults allocate substantial memory; argument bounds allow up to 32 threads but do not validate length beyond `atoi`.

## Test/Build Signals
Build/run signal is thread progress output and completion under native and TSan builds for throughput comparison.
