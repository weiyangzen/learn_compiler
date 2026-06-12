# Research: sources/llvm-project/libcxx/include/__math/hyperbolic_functions.h

## Purpose

`hyperbolic_functions.h` defines libc++ internal overloads for `cosh`, `sinh`, and `tanh`.

## Important APIs and Data Structures

- `cosh(float/double/long double)` maps to `__builtin_cosh*`.
- `sinh(float/double/long double)` maps to `__builtin_sinh*`.
- `tanh(float/double/long double)` maps to `__builtin_tanh*`.
- Integral overloads are SFINAE-enabled and convert arguments to `double`.

## Control Flow

All functions are inline, `noexcept`, and selected at compile time by exact floating overloads or integral templates.

## Dependencies

The file depends on `__config`, `enable_if`, and `is_integral`.

## Integration Points

It is part of libc++'s internal `<cmath>` implementation layer and is imported by public math overload definitions.

## Risks

Overflow for large `sinh`/`cosh`, signed-zero behavior, NaNs, and errno/fenv details are delegated to compiler builtins. Integral promotion to `double` is expected but can lose precision for very large integers.

## Test and Build Signals

Useful signals include overload-resolution tests, symmetry/identity checks over representative inputs, special-value tests, and platform compiler builtin coverage.
