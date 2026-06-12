# Research: sources/gcc/libstdc++-v3/include/experimental/bits/numeric_traits.h

## Purpose

This header defines an experimental replacement-style numeric traits layer inspired by P1841R1. It exposes compile-time constants for arithmetic characteristics and distinguished numeric values without routing through `std::numeric_limits`, using compiler macros and type traits to compute or specialize values directly.

## Important APIs and Data Structures

- Existence/meta utilities:
  - `__value_exists_impl`, `__value_exists`, and `__value_exists_v` detect whether a trait exposes a `value`.
  - `__value_or` returns either a trait value or a caller-provided default.
- Characteristic traits:
  - `__digits`, `__digits10`, `__max_digits10`
  - `__max_exponent`, `__max_exponent10`
  - `__min_exponent`, `__min_exponent10`
  - `__radix`
  - Backed by corresponding `*_impl` templates and arithmetic-type specializations.
- Distinguished value traits:
  - `__denorm_min`, `__epsilon`, `__finite_max`, `__finite_min`
  - `__infinity`, `__norm_min`, `__quiet_NaN`
  - `__reciprocal_overflow_threshold`, `__round_error`, `__signaling_NaN`
  - Each also has a `_v` variable template.
- IEC 559 helpers:
  - `__has_iec559_storage_format`
  - `__has_iec559_behavior<_Trait, _Tp>` and `_v` form
- The implementation is entirely template-based; there are no runtime objects.

## Control Flow

- Most traits follow one of two patterns:
  - Generic arithmetic fallback computed from type properties such as `sizeof`, signedness, or floating-point classification.
  - Explicit specialization for `float`, `double`, and `long double` using compiler-provided macros like `__FLT_DIG__` or builtins like `__builtin_inff()`.
- `__value_or` uses `if constexpr` to return a trait value only when it exists, otherwise returning a default without hard error.
- `__reciprocal_overflow_threshold_impl` is the only notable algorithm:
  - It performs a constexpr binary search between values slightly above and below `1 / finite_max`.
  - The search chooses the largest input whose reciprocal does not overflow, scaled by radix to keep the expression constexpr-friendly when overflow would otherwise break constant evaluation.
- The IEC 559 behavior flags are conditionally specialized based on predefined compiler macros such as `__FLT_HAS_INFINITY__`, `__FLT_HAS_QUIET_NAN__`, `__SUPPORT_SNAN__`, and `__FINITE_MATH_ONLY__`.

## Dependencies

- Direct include: `<type_traits>`.
- Heavy dependence on compiler predefined macros and builtins:
  - `__CHAR_BIT__`
  - `__FLT_*`, `__DBL_*`, `__LDBL_*`
  - `__builtin_inf*`, `__builtin_nan*`, `__builtin_nans*`
  - `__FINITE_MATH_ONLY__`, `__SUPPORT_SNAN__`
- Uses standard type traits such as `is_arithmetic_v`, `is_floating_point_v`, `is_signed_v`, `is_unsigned_v`, `remove_cv_t`, and `void_t`.

## Integration Points

- Consumers that want numeric trait constants without the full `numeric_limits` API can depend on these templates directly.
- The `_v` variable templates make the traits convenient for constexpr algorithms and concept-like compile-time checks.
- `__value_exists` and `__value_or` allow generic code to probe for optional numeric traits without assuming every trait is defined for every type.
- The IEC 559 helpers are an integration surface for code that needs to branch on NaN/infinity behavior guarantees rather than only storage format.

## Risks

- The header is compiler- and configuration-sensitive:
  - Many results depend directly on predefined macros, so portability to non-GCC-like environments is limited.
- Integer min/max computation uses bit-level formulas such as `-2 * (_Tp(1) << __digits_impl<_Tp>::value - 1)` and bitwise complement for maxima. These are compact but subtle, and correctness depends on the intended arithmetic model matching the target type behavior.
- `__has_iec559_storage_format` defaults to `true_type` for all types, which is intentionally optimistic and may overstate guarantees for exotic arithmetic types.
- The reciprocal-overflow threshold comment explicitly questions flush-to-zero configurations, signaling uncertainty for some floating-point environments.
- Traits are mostly meaningful only for arithmetic types; for non-arithmetic types many `*_impl` templates remain intentionally unspecialized, so generic code must guard access.

## Test/Build Signals

- This file is almost entirely compile-time infrastructure, so static assertions and constexpr evaluation are the natural validation route.
- Distinct build configurations matter:
  - finite-math-only vs. normal floating-point builds,
  - targets with or without denorm/infinity/NaN support,
  - differing `long double` formats.
- The presence of `_v` aliases and inline constexpr members suggests the file is intended to be ODR-safe in header-only use and to fail early at compile time if a trait is mis-specified.
- No runtime test harness is embedded here; build confidence comes from successful constant evaluation and agreement with platform floating-point macros.
