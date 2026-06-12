# Research: sources/llvm-project/libcxx/include/__random/chi_squared_distribution.h

## Purpose
Implements `std::chi_squared_distribution` by delegating sampling to a gamma distribution with shape `n / 2` and scale `2`.

## Important APIs/Data Structures
Defines `chi_squared_distribution<_RealType>`, nested `param_type` with degrees of freedom `__n_`, accessors, `param()`, min/max, equality, and stream operators.

## Control Flow
Generation constructs `gamma_distribution<result_type>(n / 2, 2)` and invokes it on the supplied URNG. Serialization writes and reads only `n`.

## Dependencies
Depends on `gamma_distribution`, `is_valid.h`, `<limits>`, and `iosfwd`.

## Integration Points
Builds on the shared gamma distribution implementation and exposes the standard `<random>` chi-squared API.

## Risks
Runtime validity of `n > 0` is not checked. Numerical and performance behavior inherits from `gamma_distribution`.

## Test/Build Signals
Tests should cover default `n`, custom degrees of freedom, stream round trips, invalid real type rejection, and fixed-engine reproducibility.
