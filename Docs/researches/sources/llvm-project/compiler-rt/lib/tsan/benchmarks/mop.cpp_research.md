# Research: sources/llvm-project/compiler-rt/lib/tsan/benchmarks/mop.cpp

## Purpose
Synthetic benchmark for `__tsan_read/write{1,2,4,8}` memory operation instrumentation and deduplication paths.

## Important APIs/Data Structures
Templates `thread<T, write>`, `test<T, write>`, and `testw<write>` select access size and read/write mode.

## Control Flow
Two threads alternate using an atomic `turn` and futex wait/wake. Each turn performs repeated typed accesses over a static volatile array, forcing TSan memory access hooks for selected sizes.

## Dependencies
Depends on pthreads, Linux futex syscalls, atomics builtins, and libc parsing/printing.

## Integration Points
Used by maintainers when updating hot function assembly expectations and measuring memory-operation overhead.

## Risks
Linux-specific futex use limits portability. The benchmark intentionally serializes turns, so it measures instrumentation overhead more than application contention.

## Test/Build Signals
Build/run signal is printed mode such as `write8` or `read4` and successful completion; performance numbers feed `check_analyze.sh` update decisions.
