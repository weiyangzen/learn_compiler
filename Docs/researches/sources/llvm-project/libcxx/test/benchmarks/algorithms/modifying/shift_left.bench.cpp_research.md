# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/modifying/shift_left.bench.cpp

## Purpose
Benchmarks worst-case one-element `std::shift_left` on vector, deque, and list containers.

## Important APIs/Data Structures
A wrapper calls `std::shift_left(first,last,n)`. The benchmark uses `std::move`, `std::next`, random generation, and arguments 32, 50, 1024, and 8192.

## Control Flow
The setup creates a random container and fixes `n=1`. During timing it saves the first element, shifts left, restores the overwritten last element from the saved value, and records the returned iterator.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
The manual restoration is essential; without it the range would become progressively moved-from. Only the standard algorithm is registered because the file notes ranges `shift_left` is not implemented yet.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
