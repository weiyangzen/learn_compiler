# Research: sources/llvm-project/libc/benchmarks/gpu/src/math/expf_benchmark.cpp

## Purpose
This file registers GPU throughput benchmarks for single-precision `expf` across subnormal, core, finite, underflow, and overflow input ranges.

## Important APIs/Data Structures
Macros `RANDOM_INPUT` and `BENCH` create single-wave benchmarks at vector lengths 1, 128, 1024, and 4096 using `MathPerf<float>::run_throughput()`.

## Control Flow
Each benchmark constructs a float distribution, times libc `expf` or optional vendor `__nv_expf`/`__ocml_exp_f32`, and returns cycles per call.

## Dependencies
It depends on the GPU benchmark framework, random utilities, stdint proxy, `src/math/expf.h`, and optionally `platform.h`.

## Integration Points
The source is one of the math suite executables built by GPU benchmark CMake and compares libc single-precision exponential throughput with vendor libraries when available.

## Risks
Input ranges are hardcoded around float exponent limits. Vendor comparisons depend on external bitcode discovery and correct macro definitions.

## Test/Build Signals
Runtime output includes `ExpfSubnormal`, `ExpfCoreRange`, `ExpfFinite`, `ExpfUnderflow`, `ExpfOverflow`, and optional vendor variants.
