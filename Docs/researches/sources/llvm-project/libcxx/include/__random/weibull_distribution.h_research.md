# Research: sources/llvm-project/libcxx/include/__random/weibull_distribution.h

## Purpose
Implements `std::weibull_distribution`, producing non-negative real variates with shape `a` and scale `b`.

## Important APIs/Data Structures
The template exposes `result_type`, nested `param_type` storing `__a_` and `__b_`, constructors, `operator()`, `a`, `b`, `param`, min/max, equality, and stream operators.

## Control Flow
Sampling draws from `exponential_distribution<result_type>()`, raises the result to `1 / a`, and scales by `b`. `reset` is a no-op because no generator state is cached.

## Dependencies
Uses `exponential_distribution`, random real-type validation, `<cmath>`, `<limits>`, and stream declarations.

## Integration Points
Part of the standard `<random>` distribution set. It delegates core randomness to the exponential distribution implementation and uses standard `param_type` and stream conventions.

## Risks
The header does not validate positive `a` and `b`; invalid parameters can produce infinities, NaNs, or divide-by-zero. Statistical behavior depends on exponential distribution correctness.

## Test/Build Signals
Tests should cover default parameters, custom shape/scale, deterministic fixed-engine output, stream round trips, min/max, and statistical smoke tests for representative parameters.
