# Research: sources/llvm-project/libc/benchmarks/gpu/src/math/log_benchmark.cpp

## Purpose
This file registers GPU throughput benchmarks for double-precision `log` over subnormal, around-one, medium-magnitude, and normal ranges.

## Important APIs/Data Structures
Macros `RANDOM_INPUT_UniformExponent`, `RANDOM_INPUT_UniformLinear`, and `BENCH` create single-wave benchmarks at vector lengths 1, 128, 1024, and 4096.

## Control Flow
Exponent-distributed log inputs force positive signs, linear around-one inputs use constants for `exp(-1)` and `exp(1)`, and `MathPerf<double>::run_throughput()` measures libc or optional vendor log functions.

## Dependencies
It depends on the GPU benchmark framework, random utilities, stdint proxy, sign support, `src/math/log.h`, and optionally `platform.h` for `__nv_log` or `__ocml_log_f64`.

## Integration Points
The file contributes double-precision logarithm throughput coverage to the GPU math benchmark suite.

## Risks
Log inputs must remain positive; the forced-sign exponent distribution and positive linear range are essential to avoid measuring domain-error paths. Vendor symbols are conditional.

## Test/Build Signals
Runtime rows include `LogSubnormal`, `LogAroundOne`, `LogMedMag`, `LogNormal`, and optional `Nv*` or `Amd*` rows.
