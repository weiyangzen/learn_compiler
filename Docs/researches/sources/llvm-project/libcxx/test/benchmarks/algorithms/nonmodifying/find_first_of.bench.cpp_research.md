# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/nonmodifying/find_first_of.bench.cpp

## Purpose
Benchmarks `std::find_first_of` and its predicate overload with small and large needles.

## Important APIs/Data Structures
Wrappers call `std::find_first_of` with iterator pairs and optional equality predicate. Vector, deque, and list containers are registered.

## Control Flow
The small-needle block uses a needle with values absent from the haystack. The large-needle block builds a needle of size `size/2` and places one matching value about 10% into the haystack to drive nested search behavior.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
Needle size and match placement are coupled to input size. The benchmark does not cover successful small-needle early matches.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
