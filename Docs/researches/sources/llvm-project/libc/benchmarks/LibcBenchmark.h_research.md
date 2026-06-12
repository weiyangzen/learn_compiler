# Research: sources/llvm-project/libc/benchmarks/LibcBenchmark.h

## Purpose
This header defines the generic CPU benchmark sampling algorithm and shared benchmark model types.

## Important APIs/Data Structures
Key types are `Duration`, `BenchmarkLog`, `BenchmarkOptions`, `BenchmarkStatus`, `BenchmarkState`, `BenchmarkResult`, `CacheInfo`, `HostState`, `internal::Measurement`, `internal::RefinableRuntimeEstimation`, `internal::RuntimeEstimationProgression`, `CircularArrayRef`, and `ByteConstrainedArray`. The central function is the templated `benchmark()`.

## Control Flow
`benchmark()` repeatedly asks a parameter provider for a batch, times function execution across the batch, updates a cumulative per-iteration estimate, records optional log state, and stops on precision, duration, sample, or iteration limits. `cycle()` helpers expose finite circular views over arrays for repeated batch parameters.

## Dependencies
It depends on Google Benchmark's `DoNotOptimize`, LLVM ArrayRef/SmallVector, chrono, array, math, cstdint, optional, and the implementation in `LibcBenchmark.cpp` for requirements and host state.

## Integration Points
Memory benchmarks build on this generic sampling loop, and JSON serialization uses the shared options/result/host structures.

## Risks
The function under test must not be optimized away or speculatively parallelized in ways that hide cost. Bad scaling factors can be fatal, and very small side-effect-free functions are explicitly unsuitable for this harness.

## Test/Build Signals
The `libc-benchmark-test` target verifies stopping modes, logging, circular iteration, and byte-constrained storage behavior.
