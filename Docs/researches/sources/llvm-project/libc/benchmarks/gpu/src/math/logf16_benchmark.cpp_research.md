# Research: sources/llvm-project/libc/benchmarks/gpu/src/math/logf16_benchmark.cpp

## Purpose
This file registers GPU throughput benchmarks for half-precision `logf16` over subnormal, around-one, medium-magnitude, and normal ranges.

## Important APIs/Data Structures
Macros `RANDOM_INPUT_UniformExponent`, `RANDOM_INPUT_UniformLinear`, and `BENCH` create single-wave float16 benchmarks at vector lengths 1, 128, 1024, and 4096.

## Control Flow
The benchmark forces positive exponent-distributed inputs or samples a positive linear interval around one, then measures libc `logf16` or optional AMD OCML `__ocml_log_f16` throughput.

## Dependencies
It depends on the GPU benchmark framework, random utilities, stdint proxy, float16 type-property support, sign support, `src/math/logf16.h`, and optionally `platform.h`.

## Integration Points
The math CMake suite uses this source to cover half-precision logarithm performance on GPU targets.

## Risks
Float16 literal and type support must be available. There is no NVPTX vendor half-precision log comparison in this file.

## Test/Build Signals
Runtime output includes `Logf16Subnormal`, `Logf16AroundOne`, `Logf16MedMag`, `Logf16Normal`, and optional AMD variants.
