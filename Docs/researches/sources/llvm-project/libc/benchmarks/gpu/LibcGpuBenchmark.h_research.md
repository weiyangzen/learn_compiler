# Research: sources/llvm-project/libc/benchmarks/gpu/LibcGpuBenchmark.h

## Purpose
This header declares the GPU benchmark framework, including sampling options, result types, benchmark target wrappers, registration macros, and math throughput helpers.

## Important APIs/Data Structures
Important types are `BenchmarkOptions`, `RefinableRuntimeEstimator`, `RuntimeEstimationProgression`, `BenchmarkResult`, `BenchmarkTarget`, `Benchmark`, and `MathPerf<T>`. Macros include `BENCHMARK`, `BENCHMARK_N_THREADS`, `SINGLE_THREADED_BENCHMARK`, and `SINGLE_WAVE_BENCHMARK`.

## Control Flow
Benchmark source files define functions returning cycle counts, wrap them in static `Benchmark` objects via macros, and the runtime calls each target by call index until iteration, sample, duration, and precision conditions stop the loop. `MathPerf` generates deterministic per-thread random inputs and calls target math functions through timing `throughput()` helpers.

## Dependencies
It depends on GPU random distributions, architecture timing support, libc stdint proxy, libc C++ array/string/type traits/algorithm, FPBits/sqrt, and libc macro config.

## Integration Points
This is the common API used by all listed GPU ctype and math benchmark files.

## Risks
Static registration order and fixed registry capacity constrain benchmark additions. `num_threads` uses `uint32_t(-1)` as a sentinel for all allocated threads. Stopping thresholds are tuned for GPU timing and may need adjustment by architecture.

## Test/Build Signals
Successful compilation of benchmark sources using the macros and printed benchmark tables from `Benchmark::run_benchmarks()` validate the framework.
