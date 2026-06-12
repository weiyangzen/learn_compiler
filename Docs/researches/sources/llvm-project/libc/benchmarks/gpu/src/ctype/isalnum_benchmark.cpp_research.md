# Research: sources/llvm-project/libc/benchmarks/gpu/src/ctype/isalnum_benchmark.cpp

## Purpose
This file registers GPU latency benchmarks for libc `isalnum` over representative input characters.

## Important APIs/Data Structures
It defines `BM_IsAlnum()`, `BM_IsAlnumCapital()`, and `BM_IsAlnumNotAlnum()`, then registers all-thread, single-thread, and single-wave variants for the lowercase case plus all-thread variants for uppercase and non-alphanumeric cases.

## Control Flow
Each benchmark function sets a fixed `char`, calls `LIBC_NAMESPACE::latency(LIBC_NAMESPACE::isalnum, x)`, and returns the measured cycles to the GPU benchmark framework.

## Dependencies
It depends on `benchmarks/gpu/LibcGpuBenchmark.h` and `src/ctype/isalnum.h`.

## Integration Points
The ctype CMake file builds this source into a hermetic GPU benchmark executable using the common registry and timing framework.

## Risks
Fixed inputs cover only a few ctype branches, so they measure representative cases rather than the full input range. Architecture timing helpers must support `char` return handling.

## Test/Build Signals
Runtime output should contain `IsAlnum`, `IsAlnumSingleThread`, `IsAlnumSingleWave`, `IsAlnumCapital`, and `IsAlnumNotAlnum` rows.
