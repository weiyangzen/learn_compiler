# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/modifying/unique.bench.cpp

## Purpose
Measures in-place `std::unique` and predicate `std::unique` on vector, deque, and list for contiguous duplicate runs and sprinkled duplicate pairs.

## Important APIs/Data Structures
Wrappers call `std::unique(first,last)` and `std::unique(first,last,pred)`. Predicate comparisons use `benchmark::DoNotOptimize`; input values come from `Generate` and `random_different_from`.

## Control Flow
Both benchmark blocks allocate a batch of ten containers because `unique` mutates its input. The contiguous case fills half `x` then half `y`; the sprinkled case repeats `x,x,y,y`. After each batch, timing is paused to repopulate containers.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
The sprinkled populate path asserts size is divisible by 4; registered sizes 32, 52, 1024, and 8192 satisfy it. Restoration work is excluded but still affects benchmark complexity and memory pressure.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
