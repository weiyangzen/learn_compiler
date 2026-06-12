# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/partitions/is_partitioned.bench.cpp

## Purpose
Benchmarks `std::is_partitioned` on partitioned and deliberately unpartitioned vector, deque, and list inputs.

## Important APIs/Data Structures
A local `compute_median` copies the range and uses `std::nth_element`. The benchmark wraps `std::is_partitioned(first,last,pred)` and uses `std::partition` for setup.

## Control Flow
Random data is partitioned around the median with predicate `element <= median`. For unpartitioned cases, a median element is swapped with the last element. Timed iterations call `is_partitioned` and protect the result.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
The setup asserts partition state before timing. The unpartitioned case depends on finding a median value and may have duplicate-median subtleties.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
