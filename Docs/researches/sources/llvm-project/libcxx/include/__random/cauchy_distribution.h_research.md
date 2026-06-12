# Research: sources/llvm-project/libcxx/include/__random/cauchy_distribution.h

## Purpose
Implements `std::cauchy_distribution`, transforming uniform real samples into Cauchy-distributed values with location `a` and scale `b`.

## Important APIs/Data Structures
Defines `cauchy_distribution<_RealType>`, nested `param_type` storing `__a_` and `__b_`, property accessors, `param()`, infinite min/max, equality, and stream operators.

## Control Flow
Generation validates the URNG type, draws a uniform real value, applies `a + b * tan(pi * u)`, and returns the result. Serialization writes and reads `a` and `b`.

## Dependencies
Depends on `uniform_real_distribution`, `is_valid.h`, `<cmath>`, `<limits>`, and `iosfwd`.

## Integration Points
Included by public `<random>` distribution aggregation and follows the same `param_type`/operator pattern as other real distributions.

## Risks
The code intentionally lets the tangent argument approach `pi/2`; extreme finite values are possible. Runtime validity of `b > 0` is not enforced.

## Test/Build Signals
Tests should cover default parameters, custom location/scale, serialization, valid real type static assertions, and deterministic output with fixed engines.
