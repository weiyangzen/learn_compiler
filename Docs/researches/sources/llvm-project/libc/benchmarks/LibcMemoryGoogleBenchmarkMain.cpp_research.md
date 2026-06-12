# Research: sources/llvm-project/libc/benchmarks/LibcMemoryGoogleBenchmarkMain.cpp

## Purpose
This file registers Google Benchmark tests for libc memory functions over empirical size distributions and implementation configurations.

## Important APIs/Data Structures
It defines the templated `Runner<SetupType, ConfigurationType>` and the `BENCHMARK_MEMORY_FUNCTION` macro, which registers `BM_Memcpy`, `BM_Memmove`, `BM_Memcmp`, `BM_Bcmp`, `BM_Memset`, and `BM_Bzero`.

## Control Flow
For each benchmark argument pair, the runner selects a size distribution and implementation configuration, randomizes a parameter batch, repeatedly calls the setup's `Call()` while Google Benchmark runs batches, then reports bytes processed, items processed, labels, and a `bytes_per_cycle` counter.

## Dependencies
It depends on generic and memory benchmark headers, memory distributions, Google Benchmark, LLVM ArrayRef/Twine, chrono, cstdint, random, and externally defined configuration getter functions.

## Integration Points
The CMake target `libc.benchmarks.memory_functions.opt_host` links this file with default implementation lists and optimized host libc memory targets.

## Risks
The random generator is seeded from wall-clock time, so exact parameter batches are not reproducible. The custom `bytes_per_cycle` counter divides by CPU cycles per second, so interpretation depends on Google Benchmark CPU info.

## Test/Build Signals
Running the Google Benchmark executable should enumerate distribution/configuration pairs with labels and throughput counters for each memory function.
