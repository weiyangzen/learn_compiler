# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/nonmodifying/equal.bench.cpp

## Purpose
Measures `std::equal` three-iterator, four-iterator, and predicate overloads, plus aligned and unaligned vector<bool> equality.

## Important APIs/Data Structures
Wrappers normalize the overload signatures. The vector<bool> block uses offset iterators into a larger second bit vector to test packed-bit alignment.

## Control Flow
The primary benchmark fills two containers with `x` and changes the last element of the second to `y`, forcing comparison until the end. The vector<bool> block compares all-true ranges with either aligned or offset second iterators.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
The main case is a worst-case mismatch, not equal-range success. For vector<bool>, offset arithmetic depends on registered sizes and the extra eight bits in the second vector.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
