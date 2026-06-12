# Research: sources/llvm-project/libc/benchmarks/gpu/Random.h

## Purpose
This header provides GPU-suitable pseudo-random generation and floating-point input distributions for math benchmarks.

## Important APIs/Data Structures
`RandomGenerator` implements SplitMix64 seeding plus xorshift* generation through `next64()`, `next32()`, and `next16()`. `UniformExponent<T>` samples finite values by exponent range, and `UniformLinear<T>` samples linearly over a numeric interval.

## Control Flow
Benchmarks seed a `RandomGenerator` from call index and thread id, construct a distribution, and repeatedly call it to fill input arrays. `UniformExponent` randomizes sign and mantissa while forcing exponent bounds, and `UniformLinear` maps a standard uniform double to the requested range.

## Dependencies
It depends on libc stdint proxy, libc C++ algorithm/optional/type traits, FPBits, macro attributes/config/type properties, and sign support.

## Integration Points
GPU math benchmarks use these distributions through `MathPerf` to generate repeatable but varied throughput inputs across lanes and calls.

## Risks
The generators are benchmark utilities, not cryptographic RNGs. Float16, float, and double are the only supported types. Distribution bounds are clamped, which can hide out-of-range caller inputs.

## Test/Build Signals
Compilation of math benchmarks for float16/float/double validates type support; runtime signal is stable benchmark execution without Inf/NaN generation from `UniformExponent`.
