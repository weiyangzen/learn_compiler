# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/sorting/common.h

## Purpose
Provides shared data generators and a comparable `NonIntegral` type for libc++ sorting and heap benchmarks.

## Important APIs/Data Structures
Exports `support::quicksort_adversarial_data`, sorted/reversed/pipe-organ/heap/shuffled/repeated data generators, and `support::NonIntegral` with all relational operators.

## Control Flow
Most generators fill a vector with `iota` and transform ordering via reverse, make_heap, shuffle, or zero initialization. The quicksort adversarial generator uses McIlroy-style gas/candidate logic inside a sort comparator to force bad pivot choices in vulnerable quicksorts.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
`quicksort_adversarial_data` asserts `n > 0` and requires integral `T`. The comparator mutates captured vector state during sort, so it is a specialized benchmark generator rather than a general-purpose ordering predicate.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
