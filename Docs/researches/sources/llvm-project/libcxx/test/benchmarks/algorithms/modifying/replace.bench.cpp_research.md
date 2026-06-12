# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/modifying/replace.bench.cpp

## Purpose
Benchmarks `std::replace` and `std::replace_if` on vector, deque, and list inputs, separating prefix-heavy replacement from alternating sprinkled replacement to expose branch and iterator-layout costs.

## Important APIs/Data Structures
Generic lambdas wrap the two algorithms. Inputs use `Generate<ValueType>::random()` and `random_different_from`; Google Benchmark registers size arguments 32, 50, 1024, and 8192.

## Control Flow
`main` builds two registration blocks. The prefix case fills half the container with `x` and half with `y`; the sprinkled case alternates `x` and `y`. Each timed iteration replaces `x` with `z`, prevents optimization, then swaps `x` and `z` so the next iteration restores the logical search value.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
The benchmark intentionally mutates data every iteration; missing the value swap would make later iterations measure no replacements. Non-power-of-two size 50 helps catch alignment assumptions, but odd sizes are split by integer half in the prefix case.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
