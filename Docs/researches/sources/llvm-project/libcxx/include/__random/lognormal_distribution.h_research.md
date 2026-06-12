# Research: sources/llvm-project/libcxx/include/__random/lognormal_distribution.h

## Purpose
Implements `std::lognormal_distribution` by exponentiating samples from an underlying normal distribution.

## Important APIs/Data Structures
Defines `lognormal_distribution<_RealType>`, nested `param_type` with `m` and `s`, and an internal `normal_distribution<result_type> __nd_`. Provides `reset`, `param`, min/max, equality, and stream operators delegated to the normal distribution.

## Control Flow
Generation calls the underlying normal distribution, either with stored parameters or translated temporary normal `param_type`, then returns `exp(sample)`. Reset clears the underlying normal cache.

## Dependencies
Depends on `normal_distribution`, `is_valid.h`, `<cmath>`, `<limits>`, and `iosfwd`.

## Integration Points
Composes directly with `normal_distribution`, including serialization of cached spare normal values.

## Risks
Runtime validity of `s > 0` is trusted. Exponentiation can overflow to infinity for large normal samples. Equality includes the underlying normal distribution cache state.

## Test/Build Signals
Tests should cover default/custom parameters, reset clearing cached state, serialization round trips, deterministic fixed-engine output, and overflow-adjacent behavior.
