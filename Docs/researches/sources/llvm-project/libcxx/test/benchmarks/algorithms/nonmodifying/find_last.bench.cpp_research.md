# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/nonmodifying/find_last.bench.cpp

## Purpose
Benchmarks C++23 `std::ranges::find_last`, `find_last_if`, and `find_last_if_not` with the last match at 10% and 90% positions.

## Important APIs/Data Structures
The direct ranges algorithm and predicate wrappers are used. It covers vector<char>, vector<int>, deque<int>, list<int>, and forward_list<int>.

## Control Flow
Each block fills the container with `x`, places distinct `y` at either 10% or 90%, and then calls the selected find-last variant in the timed loop.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
Forward-list find-last requires full traversal even when a match is near the end. The file is C++23-only and names use `rng::` to distinguish ranges algorithms.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
