# Research: sources/llvm-project/compiler-rt/lib/tsan/benchmarks/start_many_threads.cpp

## Purpose
Mini-benchmark for TSan overhead and memory use when creating many threads.

## Important APIs/Data Structures
Uses global `pthread_barrier_t all_threads_ready`, `Thread`, and `main` with configurable thread count.

## Control Flow
The main thread initializes a barrier, creates many threads that immediately wait on it, releases them, joins all threads, and frees the handle array.

## Dependencies
Depends on pthreads/libc and a compiler that can build the benchmark with or without `-fsanitize=thread`.

## Integration Points
Stresses TSan thread lifecycle metadata allocation, barrier interception, and cleanup paths.

## Risks
Very large thread counts can exhaust OS limits or memory; comments record historical TSan overhead observations rather than assertions.

## Test/Build Signals
Build/run signal is successful thread creation/join for the requested count and external measurement of time/RSS.
