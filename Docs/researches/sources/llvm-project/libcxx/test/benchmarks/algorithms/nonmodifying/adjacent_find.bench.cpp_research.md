# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/nonmodifying/adjacent_find.bench.cpp

## Purpose
Benchmarks `std::adjacent_find` and its predicate overload on an alternating sequence with no adjacent equal pair, forcing full-range scans.

## Important APIs/Data Structures
Wrappers call `std::adjacent_find` with and without a custom equality predicate. Containers are vector, deque, and list; sizes include 8, 50, 1024, 8192, and 1<<20.

## Control Flow
Each setup generates two distinct values and fills the container as `x,y,x,y,...`. The timed loop protects the container, calls the selected algorithm, and protects the returned iterator.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
The no-match pattern measures worst-case traversal but not early-exit behavior. Odd sizes preserve the alternating pattern with a trailing `x`.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
