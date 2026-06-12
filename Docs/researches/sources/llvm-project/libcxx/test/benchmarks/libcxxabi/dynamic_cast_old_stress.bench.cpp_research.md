# Research: sources/llvm-project/libcxx/test/benchmarks/libcxxabi/dynamic_cast_old_stress.bench.cpp

## Purpose
`dynamic_cast_old_stress.bench.cpp` benchmarks libc++ legacy stress shapes for `dynamic_cast` across wide and deep inheritance behavior under Google Benchmark.

## Important APIs/Data Structures
Important source-level entry points include `C`, `B`, `makeB`, `A`, `CastTo`. Registered benchmark cases include `CastTo<B<Width / 2, Depth>>`, `CastTo<A<Width, Depth>>`; the file also uses 0 dynamic `benchmark::RegisterBenchmark` registrations.

## Control Flow
The benchmark initializes representative inputs outside the measured loop, then iterates over `benchmark::State` while protecting observed values with `benchmark::DoNotOptimize` and, where present, `benchmark::ClobberMemory`. Parameterized cases are attached through `BENCHMARK`, `BENCHMARK_CAPTURE`, `RegisterBenchmark`, `Arg`, `Range`, or `Apply` calls.

## Dependencies
The direct dependencies visible in this file are `<cassert>`, `<cstddef>`, `<utility>`, `"benchmark/benchmark.h"`.

## Integration Points
It integrates with the libc++ benchmark test suite as a standalone benchmark translation unit. Lit feature annotations and Google Benchmark registration decide when and how the case is built and run.

## Risks
Results are sensitive to optimizer visibility, allocator behavior, generated input distribution, library configuration, and whether setup work is accidentally included in the timed region.

## Test/Build Signals
Build/test signals are the lit annotations `UNSUPPORTED: c++03, c++11`, successful compilation, benchmark discovery by the Google Benchmark runner, and stable non-empty timing output for the registered cases.
