# Research: sources/llvm-project/libcxx/include/__cxx03/__random/weibull_distribution.h

## Purpose
Implements `std::weibull_distribution`, generating nonnegative variates with shape `a` and scale `b`.

## Important APIs/Data Structures
Defines `weibull_distribution<_RealType>` with `param_type {a, b}`, constructors, `reset`, generation overloads, accessors, min/max, equality, and stream operators.

## Control Flow
Generation samples an exponential variate with rate 1 and returns `b * pow(exponential_sample, 1/a)`. The distribution itself stores only parameters and has no cached state.

## Dependencies
Includes `exponential_distribution.h`, random real-type validation, `cmath`, `iosfwd`, and `limits`.

## Integration Points
Part of the standard random distribution family and composes the exponential distribution implementation for its inverse-transform base.

## Risks
No runtime validation enforces positive `a` and `b`; invalid parameters can create divide-by-zero, NaN, or negative scale behavior. Extreme shape values can amplify floating-point overflow/underflow.

## Test/Build Signals
Deterministic fixed-engine tests, parameter and stream round trips, min/max bounds, all valid real types, and invalid/edge parameter cases expected by the libc++ test suite.
