# Research: sources/llvm-project/libc/benchmarks/gpu/src/math/expf16_benchmark.cpp

## Purpose
This file registers GPU throughput benchmarks for half-precision `expf16` across subnormal, core, finite, underflow, and overflow input ranges.

## Important APIs/Data Structures
Macros `RANDOM_INPUT` and `BENCH` create single-wave benchmarks for vector lengths 1, 128, 1024, and 4096 using `float16` distributions.

## Control Flow
Each benchmark uses `UniformExponent<float16>` or `UniformLinear<float16>` to create inputs, calls `MathPerf<float16>::run_throughput()` on libc `expf16` or optional OCML `__ocml_exp_f16`, and returns cycles per call.

## Dependencies
It depends on the GPU benchmark framework, random utilities, stdint proxy, float16 type-property support, `src/math/expf16.h`, and optionally `platform.h` for AMDGPU vendor math.

## Integration Points
The math benchmark suite uses this file to measure half-precision exponential performance on GPU targets that support `float16`.

## Risks
NVPTX vendor half-precision comparison is not registered here. Float16 literal support and target type availability are required for compilation.

## Test/Build Signals
Runtime output should include `Expf16Subnormal`, `Expf16CoreRange`, `Expf16Finite`, `Expf16Underflow`, `Expf16Overflow`, and optional `Amd*` rows.
