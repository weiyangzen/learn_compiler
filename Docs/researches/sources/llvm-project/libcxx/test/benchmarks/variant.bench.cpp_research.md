# Research: sources/llvm-project/libcxx/test/benchmarks/variant.bench.cpp

## Purpose
`variant.bench.cpp` benchmarks libc++ `std::visit` over generated `std::variant` arrays behavior under Google Benchmark.

## Important APIs/Data Structures
Important source-level entry points include `S`, `genVariants`, `BM_Visit`. Registered benchmark cases include `BM_Visit<1, 1>`, `BM_Visit<1, 8>`, `BM_Visit<1, 100>`, `BM_Visit<2, 1>`, `BM_Visit<2, 8>`, `BM_Visit<2, 50>`, `BM_Visit<3, 1>`, `BM_Visit<3, 8>`, and 1 more; the file also uses 0 dynamic `benchmark::RegisterBenchmark` registrations.

## Control Flow
The benchmark initializes representative inputs outside the measured loop, then iterates over `benchmark::State` while protecting observed values with `benchmark::DoNotOptimize` and, where present, `benchmark::ClobberMemory`. Parameterized cases are attached through `BENCHMARK`, `BENCHMARK_CAPTURE`, `RegisterBenchmark`, `Arg`, `Range`, or `Apply` calls.

## Dependencies
The direct dependencies visible in this file are `<array>`, `<variant>`, `"benchmark/benchmark.h"`, `"GenerateInput.h"`.

## Integration Points
It integrates with the libc++ benchmark test suite as a standalone benchmark translation unit. Lit feature annotations and Google Benchmark registration decide when and how the case is built and run.

## Risks
Results are sensitive to optimizer visibility, allocator behavior, generated input distribution, library configuration, and whether setup work is accidentally included in the timed region.

## Test/Build Signals
Build/test signals are the lit annotations `UNSUPPORTED: c++03, c++11, c++14, c++17`, successful compilation, benchmark discovery by the Google Benchmark runner, and stable non-empty timing output for the registered cases.
