# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/nonmodifying/starts_with.bench.cpp

## Purpose
Benchmarks C++23 `std::ranges::starts_with` and predicate overloads with a mismatch at the end of equal-length ranges.

## Important APIs/Data Structures
The direct ranges algorithm and a predicate wrapper are registered for vector, deque, and list containers.

## Control Flow
Two containers are filled with `x`; the last element of the second is changed to distinct `y`. Timed iterations call starts-with over both full ranges and protect the boolean result.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
The scenario forces near-complete comparison and does not measure early mismatch or successful prefix detection. The file is unsupported before C++23.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
