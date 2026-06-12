# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/nonmodifying/search_n.bench.cpp

## Purpose
Benchmarks `std::search_n` and predicate overloads when the requested run length never appears but many short almost-runs do.

## Important APIs/Data Structures
Wrappers call `std::search_n(first,last,n,value)` and predicate overload. The setup uses `getRandomInteger` from the benchmark input helpers to break runs.

## Control Flow
A haystack is filled with `x`, then positions are periodically changed to `y` at random intervals shorter than `n=size/10`. Timed iterations search for `n` consecutive `x` values.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
Random gap generation happens at setup and shapes the adversarial pattern. The benchmark only covers no-match behavior for vector, deque, and list.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
