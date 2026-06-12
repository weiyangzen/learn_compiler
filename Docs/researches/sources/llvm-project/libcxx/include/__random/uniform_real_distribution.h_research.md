# Research: sources/llvm-project/libcxx/include/__random/uniform_real_distribution.h

## Purpose
Implements `std::uniform_real_distribution`, producing real values in the interval controlled by parameters `a` and `b`.

## Important APIs/Data Structures
The template exposes `result_type`, nested `param_type` with `__a_` and `__b_`, constructors, `operator()`, `a`, `b`, `param`, min/max, equality, and stream operators.

## Control Flow
Sampling calls `std::generate_canonical` with the requested real type precision, scales by `b - a`, and offsets by `a`. `reset` is a no-op because the distribution has no cached state.

## Dependencies
Uses `generate_canonical`, random type validation, `<limits>`, and stream declarations.

## Integration Points
Used directly by users and internally by distributions such as `poisson_distribution` and `piecewise_linear_distribution`. It accepts any valid URNG through libc++'s static assertion.

## Risks
The implementation assumes valid `a <= b` standard preconditions. Floating rounding near `b` and precision differences in `generate_canonical` are important compatibility areas. Stream operators must preserve scientific/fixed flags through `__save_flags`.

## Test/Build Signals
Tests should verify default and custom bounds, fixed-engine deterministic outputs, generated values within expected bounds, real type variants, parameter equality, and stream round trips.
