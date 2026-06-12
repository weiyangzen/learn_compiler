# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/nonmodifying/search.bench.cpp

## Purpose
Benchmarks `std::search` and predicate overloads for no-match, near-match, same-length, and single-element needle scenarios.

## Important APIs/Data Structures
Wrappers call `std::search` with and without equality predicate. Vector, deque, and list are registered for each scenario.

## Control Flow
No-match uses a 10% needle absent from the haystack. Near-match repeats `n-1` matching prefixes. Same-length compares ranges of equal size that differ, and single-element searches for one absent element.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
Near-match construction is intentionally adversarial for substring-style search. Registered sizes avoid tiny inputs for the 10% needle cases.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
