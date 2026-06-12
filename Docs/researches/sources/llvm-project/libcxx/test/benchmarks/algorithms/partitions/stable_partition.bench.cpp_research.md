# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/partitions/stable_partition.bench.cpp

## Purpose
Benchmarks `std::stable_partition` on dense, sparse, and allocation-failure fallback scenarios across vector, deque, and list.

## Important APIs/Data Structures
Uses median computation, `std::stable_partition`, `std::partition`, `std::partition_point`, `std::swap_ranges`, and `std::get_temporary_buffer` interception in the alloc-fails block.

## Control Flow
Dense toggles opposite predicates each iteration. Sparse partitions once, swaps ranges around the boundary, times stable partition, then reshuffles under paused timing. The allocation-failure block runs under a failure-inducing temporary-buffer hook and alternates predicates.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
The allocation-failure path is sensitive to library internals and test harness support. Sparse cases require careful re-disordering to avoid measuring already-partitioned input.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
