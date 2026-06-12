# Research: sources/llvm-project/libcxx/include/__math/roots.h

## Purpose
Provides internal overloads for root functions `sqrt` and `cbrt`.

## Important APIs/Data Structures
Defines `float`, `double`, `long double`, and integral overloads returning `double`. `cbrt` overloads are `[[nodiscard]]`.

## Control Flow
Each overload forwards to compiler builtins. Integral overloads are selected with `is_integral` and use the double builtin.

## Dependencies
Uses `__config`, `enable_if`, and `is_integral`.

## Integration Points
Used by public `<cmath>` and by other internal math code such as `hypot.h`.

## Risks
Negative inputs, signed zero, infinities, and NaNs rely on builtin correctness. Return type stability for integral overloads is important for standard conformance.

## Test/Build Signals
Tests should cover exact overloads, integral arguments, negative values, signed zero, infinities, NaNs, and use from dependent headers.
