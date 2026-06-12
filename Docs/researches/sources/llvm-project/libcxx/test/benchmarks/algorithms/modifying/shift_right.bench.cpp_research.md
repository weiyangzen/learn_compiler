# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/modifying/shift_right.bench.cpp

## Purpose
Benchmarks worst-case one-element `std::shift_right` on vector, deque, and list containers.

## Important APIs/Data Structures
A wrapper calls `std::shift_right(first,last,n)`. It depends on generated random input, `std::move`, and Google Benchmark arguments 32, 50, 1024, and 8192.

## Control Flow
The benchmark saves the last element, shifts the entire range right by one, restores the first element, and protects the result iterator. This preserves usable container state across iterations.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
The benchmark relies on `size >= 32`; smaller sizes would make the saved endpoints invalid. It excludes ranges support because the source states ranges `shift_right` is not implemented yet.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
