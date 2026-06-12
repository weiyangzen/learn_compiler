# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/modifying/shuffle.bench.cpp

## Purpose
Measures `std::shuffle` over vector and deque random-access containers.

## Important APIs/Data Structures
A wrapper calls `std::shuffle(first,last,rng)`. The benchmark uses `std::mt19937`, random input generation, and size arguments 32, 1024, and 8192.

## Control Flow
Each benchmark creates a random container and RNG before timing. Every iteration protects the container, shuffles it in place, then protects the mutated container.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
No list case exists because `std::shuffle` requires random-access iterators. The RNG state advances continuously, so the shuffled order varies between iterations.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
