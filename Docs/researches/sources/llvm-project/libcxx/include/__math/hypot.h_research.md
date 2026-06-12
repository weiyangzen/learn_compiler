# Research: sources/llvm-project/libcxx/include/__math/hypot.h

## Purpose
Provides libc++'s internal `<cmath>` overload set for `hypot`, including two-argument overloads that forward to compiler builtins and a C++17-style three-argument implementation that avoids intermediate overflow and underflow.

## Important APIs/Data Structures
`std::__math::hypot` overloads for `float`, `double`, `long double`, arithmetic mixed types via `__promote_t`, and helper `__hypot(_Real, _Real, _Real)`. The helper uses `numeric_limits`, `fmax`, `fabs`, `sqrt`, and `ldexp`-based scaling.

## Control Flow
Binary overloads directly dispatch to `__builtin_hypot*` after overload/promotion resolution. The ternary helper computes absolute values, selects the maximum magnitude, handles zero, infinity, and NaN cases, scales large or small triples by powers of two, computes the square-root sum, and scales the result back.

## Dependencies
Depends on `__math/abs.h`, `__math/exponential_functions.h`, `__math/min_max.h`, `__math/roots.h`, arithmetic type traits, promotion traits, and `<limits>`.

## Integration Points
Included by libc++ math aggregation headers to implement `std::hypot`. It integrates with the shared `__math` overload conventions and is consumed by code expecting standard arithmetic promotion semantics.

## Risks
The three-argument path is numerically delicate: scaling thresholds, NaN/Inf handling, and promotion order must preserve standard behavior across `float`, `double`, and `long double`. Mixed integer/floating overloads can become ambiguous if promotion traits change.

## Test/Build Signals
Build signals are header-only compile coverage in libc++ `<cmath>` tests. Runtime/constexpr-adjacent tests should cover zero triples, huge/small magnitudes, infinities, NaNs, mixed arithmetic arguments, and overload return types.
