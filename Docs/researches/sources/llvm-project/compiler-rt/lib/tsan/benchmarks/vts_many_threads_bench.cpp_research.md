# Research: sources/llvm-project/compiler-rt/lib/tsan/benchmarks/vts_many_threads_bench.cpp

## Purpose
Benchmark for TSan vector timestamp worst-case behavior after many thread IDs have been created and destroyed.

## Important APIs/Data Structures
Defines an aligned `Mutex` wrapper, `GarbageThread`, `Thread`, global mutex array, barriers, and configurable counts.

## Control Flow
The program starts many short-lived garbage threads plus a smaller active set, joins the garbage threads, then lets active threads perform many mutex lock/unlock operations.

## Dependencies
Depends on pthreads/libc and a compiler that can build the benchmark with or without `-fsanitize=thread`.

## Integration Points
Exercises TSan synchronization/vector-clock costs in the presence of many historical thread IDs.

## Risks
Large defaults can be slow under TSan; bounds protect only some argument ranges. Results are workload and scheduler sensitive.

## Test/Build Signals
Build/run signal is completion after “All threads started” and “Resuming the main threads”; elapsed time compares VTS behavior across settings.
