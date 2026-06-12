# Research: sources/llvm-project/libcxx/include/__random/extreme_value_distribution.h

## Purpose
Implements `std::extreme_value_distribution`, generating Gumbel/extreme-value random values with location `a` and scale `b`.

## Important APIs/Data Structures
Defines `extreme_value_distribution<_RealType>`, nested `param_type` storing `__a_` and `__b_`, property accessors, `param()`, infinite min/max, equality, and stream operators.

## Control Flow
Generation validates URNG type, draws a uniform real, and computes `a - b * log(-log(1 - u))`. Serialization writes and reads `a` and `b`.

## Dependencies
Depends on `uniform_real_distribution`, `is_valid.h`, `<cmath>`, `<limits>`, and `iosfwd`.

## Integration Points
Part of the public real-valued `<random>` distribution set.

## Risks
Runtime validity of `b > 0` is not checked. The transform is sensitive to uniform values very close to zero or one.

## Test/Build Signals
Tests should cover default/custom parameters, stream round trips, deterministic sequences, and type validation for real result types.
