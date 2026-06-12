# Research: sources/llvm-project/libcxx/include/__random/fisher_f_distribution.h

## Purpose
Implements `std::fisher_f_distribution`, generating F-distributed values from two gamma-distributed variates.

## Important APIs/Data Structures
Defines `fisher_f_distribution<_RealType>` and nested `param_type` with numerator degrees `__m_` and denominator degrees `__n_`. It provides accessors, `param()`, min/max, equality, and stream operators.

## Control Flow
Generation validates the URNG, constructs two `gamma_distribution` instances with half-degree shapes, samples both, and returns `n * X / (m * Y)`.

## Dependencies
Depends on `gamma_distribution`, `is_valid.h`, `<limits>`, and `iosfwd`.

## Integration Points
Builds on gamma distribution and is exposed through public `<random>`.

## Risks
Runtime validity of `m > 0` and `n > 0` is trusted. Division by a very small denominator gamma sample can produce very large results.

## Test/Build Signals
Tests should cover default and custom degrees, stream round trips, deterministic fixed-engine output, and invalid real type rejection.
