# Research: sources/llvm-project/libcxx/include/__math/abs.h

## Purpose

`abs.h` provides libc++ internal overloads for `fabs` and `abs` in `std::__math`, routing C++ overload resolution to compiler builtins for floating-point and integer absolute value operations.

## Important APIs and Data Structures

- `__math::fabs(float)`, `fabs(double)`, and `fabs(long double)` call `__builtin_fabs*`.
- Integral `fabs(_A1)` is enabled only for integral types and returns `double`.
- `__math::abs(float/double/long double)` calls floating absolute builtins.
- `abs(int)`, `abs(long)`, and `abs(long long)` call `__builtin_abs`, `__builtin_labs`, and `__builtin_llabs`.

## Control Flow

All functions are inline, `noexcept`, and stateless. Overload selection happens at compile time through exact overloads and `enable_if` for integral `fabs`.

## Dependencies

The file depends on `__config`, `enable_if`, and `is_integral`. It assumes compiler support for the named builtins.

## Integration Points

These wrappers are included by public `<cmath>` plumbing and other internal math headers to avoid relying directly on global C library overloads.

## Risks

Integer `abs` preserves the standard overflow caveat for the most negative signed value. Integral `fabs` always promotes to `double`, which is intentional but can lose precision for very large integral inputs.

## Test and Build Signals

Good signals are overload-resolution tests for integer and floating inputs, `noexcept` checks, constexpr/inline build coverage where applicable, and runtime comparisons with expected C math semantics.
