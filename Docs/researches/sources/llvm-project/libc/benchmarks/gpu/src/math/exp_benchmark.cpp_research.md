# Research: sources/llvm-project/libc/benchmarks/gpu/src/math/exp_benchmark.cpp

## Purpose
This file registers GPU throughput benchmarks for double-precision `exp` across subnormal, core, finite, underflow, and overflow input ranges.

## Important APIs/Data Structures
Macros `RANDOM_INPUT` and `BENCH` create single-wave benchmarks at vector lengths 1, 128, 1024, and 4096 using either `UniformExponent<double>` or `UniformLinear<double>` distributions.

## Control Flow
Each benchmark constructs the configured distribution, uses `MathPerf<double>::run_throughput()` to time `exp` or an optional vendor function, and returns cycles per call.

## Dependencies
It depends on the GPU benchmark framework, random utilities, stdint proxy, `src/math/exp.h`, and optionally `platform.h` for `__nv_exp` or `__ocml_exp_f64`.

## Integration Points
The math CMake target links libc `exp` and optional vendor bitcode, producing comparable throughput rows for important exponential domains.

## Risks
Range constants encode expected double underflow/overflow thresholds; target math semantics or fast-math changes can alter workload behavior.

## Test/Build Signals
Runtime output includes `ExpSubnormal`, `ExpCoreRange`, `ExpFinite`, `ExpUnderflow`, and `ExpOverflow` variants and optional vendor rows.
