# Research: sources/llvm-project/libcxx/include/__math/inverse_trigonometric_functions.h

## Purpose
Implements libc++ internal overloads for `acos`, `asin`, `atan`, and two-argument `atan2`.

## Important APIs/Data Structures
Defines `float`, `double`, `long double`, integral overloads returning `double`, and mixed arithmetic `atan2` overloads returning `__promote_t<_A1, _A2>`.

## Control Flow
Single-argument functions forward directly to builtins after overload resolution. `atan2` forwards same-type floating calls to `__builtin_atan2*`; mixed arithmetic calls promote both arguments and recursively dispatch to the promoted overload.

## Dependencies
Uses `__config`, `enable_if`, `is_arithmetic`, `is_integral`, `is_same`, and `promote`.

## Integration Points
Supplies the overload foundation for public `<cmath>` inverse trigonometric functions and follows the same promotion strategy as other libc++ math wrappers.

## Risks
`atan2` parameter order must remain `y, x`; accidental swaps are a common regression. Mixed arithmetic templates can interfere with exact overloads if constraints or promotion rules change.

## Test/Build Signals
Tests should check overload return types, `atan2` quadrants, signed zero behavior, infinities, NaNs, and integral arguments.
