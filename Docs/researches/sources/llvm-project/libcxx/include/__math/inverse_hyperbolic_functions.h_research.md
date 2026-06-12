# Research: sources/llvm-project/libcxx/include/__math/inverse_hyperbolic_functions.h

## Purpose
Defines internal overloads for inverse hyperbolic math functions `acosh`, `asinh`, and `atanh`.

## Important APIs/Data Structures
Provides `float`, `double`, `long double`, and integral-template overloads for each function. Floating overloads return their corresponding floating type; integral overloads return `double`.

## Control Flow
Each overload is a thin wrapper around the compiler builtin (`__builtin_acosh*`, `__builtin_asinh*`, `__builtin_atanh*`). Integral calls are enabled by `is_integral` and forward to the double builtin after implicit conversion.

## Dependencies
Uses `__config`, `__type_traits/enable_if.h`, and `__type_traits/is_integral.h`.

## Integration Points
Participates in libc++'s `std::__math` namespace implementation for `<cmath>`, giving the public header a controlled overload set independent of platform C library declarations.

## Risks
Behavior depends on compiler builtin domain handling for out-of-range values and floating exceptions. Integral overloads intentionally collapse to `double`, so changes to enablement or return type would affect standard overload resolution.

## Test/Build Signals
Compile tests should verify overload selection and availability in supported language modes. Numeric tests should cover domain edges such as `acosh(1)`, `atanh(+-1)`, infinities, and NaNs.
