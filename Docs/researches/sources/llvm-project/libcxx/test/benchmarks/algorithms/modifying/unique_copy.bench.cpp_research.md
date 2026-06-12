# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/modifying/unique_copy.bench.cpp

## Purpose
Benchmarks `std::unique_copy` and its predicate overload for contiguous and sprinkled adjacent duplicates across vector, deque, and list inputs.

## Important APIs/Data Structures
Wrappers call `std::unique_copy(first,last,out)` and the predicate overload. Output is a vector sized to the input, with generated `x`/`y` values.

## Control Flow
The contiguous block fills half the source with `x` and half with `y`. The sprinkled block writes repeated `x,x,y,y` groups. Each timed iteration copies unique adjacent representatives to the output and records the returned iterator.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
The input is not mutated, so no per-iteration restoration is required. As in `unique`, the sprinkled pattern assumes registered sizes divisible by four.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
