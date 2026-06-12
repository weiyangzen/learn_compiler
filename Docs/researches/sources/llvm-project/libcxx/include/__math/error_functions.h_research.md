# Research: sources/llvm-project/libcxx/include/__math/error_functions.h

## Purpose

`error_functions.h` defines libc++ internal overloads for the error function family, `erf` and `erfc`, using compiler builtins.

## Important APIs and Data Structures

- `__math::erf(float/double/long double)` maps to `__builtin_erff`, `__builtin_erf`, and `__builtin_erfl`.
- Integral `erf(_A1)` is SFINAE-enabled and converts to `double`.
- `__math::erfc(float/double/long double)` maps to `__builtin_erfc*`.
- Integral `erfc(_A1)` also converts to `double`.

## Control Flow

The file contains only inline overload forwarding. Compile-time overload selection chooses exact floating overloads or integral templates.

## Dependencies

It depends on `__config`, `enable_if`, and `is_integral`, plus compiler support for the error-function builtins.

## Integration Points

Public `<cmath>` overloads can import these wrappers to provide standard names while keeping implementation details in `std::__math`.

## Risks

Accuracy, errno/fenv side effects, and special values follow compiler/libm builtin behavior. Integral inputs are promoted to `double`, matching standard overload intent but not preserving integer precision beyond double range.

## Test and Build Signals

Signals include `<cmath>` overload tests, special-value tests for infinities and NaNs, ABI-neutral inline build coverage, and platform builds where all builtins are available.
