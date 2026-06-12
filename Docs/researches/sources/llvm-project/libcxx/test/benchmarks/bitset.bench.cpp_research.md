# Research: sources/llvm-project/libcxx/test/benchmarks/bitset.bench.cpp

## Purpose
Benchmarks `std::bitset<N>::to_string()` for sparse, dense, and uniform bitsets, plus construction from `unsigned long long`.

## Important APIs/Data Structures
Defines `GenerateBitset<N>` with Bernoulli random generation and helpers for 10%, 90%, and 50% density. Registers sizes 32, 64, 8192, and 1048576.

## Control Flow
`BM_BitsetToString` builds one bitset using probability from the benchmark argument and repeatedly converts it to string. `BM_Bitset_ctor_ull` repeatedly constructs `bitset<128>` from a constant integer.

## Dependencies
Common dependencies are libc++ benchmark infrastructure, Google Benchmark (`benchmark::RegisterBenchmark`, `BENCHMARK`, `DoNotOptimize`, `ClobberMemory`), C++ standard library containers/algorithms named by the file, and local helpers such as `GenerateInput.h`, sorting `common.h`, or `atomic_wait_helper.h` where included.

## Integration Points
The file integrates as a libc++ benchmark translation unit or benchmark helper under `libcxx/test/benchmarks`. Registration happens from `main` plus `benchmark::Initialize/RunSpecifiedBenchmarks/Shutdown` or through `BENCHMARK_MAIN`; headers are consumed by sibling benchmark files.

## Risks
Random bitset generation is outside timing and uses `random_device`, so setup is nondeterministic. Very large to_string cases allocate large strings each iteration.

## Test/Build Signals
Most benchmark files declare `UNSUPPORTED` comments for older language modes, commonly C++03 through C++17, with C++23 ranges files also excluding C++20. Build signals are successful compilation against libc++ test support and Google Benchmark; runtime signals are benchmark registration names and argument ranges executing without assertions or dry-run gating failures.
