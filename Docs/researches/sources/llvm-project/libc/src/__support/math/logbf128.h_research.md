# Research: sources/llvm-project/libc/src/__support/math/logbf128.h

## Purpose
Provides the inline `logbf128` support entry point for extracting the exponent/logb value of a `float128` input. It is compiled only when `LIBC_TYPES_HAS_FLOAT128` is defined.

## Important APIs/data structures
Exports `LIBC_INLINE constexpr float128 logbf128(float128 x)` in `LIBC_NAMESPACE_DECL::math`; delegates to `fputil::logb(x)`. There are no local tables or custom structures in this header.

## Control flow
There is no local branching: the wrapper receives `x`, forwards it to FPUtil, and returns the result.

## Dependencies
`src/__support/FPUtil/ManipulationFunctions.h` supplies the implementation; bfloat16/float16/float128 variants include their type or feature macro headers; `common.h`/`macros/config.h` provide namespace and inline macros.

## Integration points
The header lives in `LIBC_NAMESPACE_DECL::math` and is intended to be included by the public libc math function implementation or tests for this exact entry point. It integrates by preserving the public C-family spelling while sharing the implementation with FPUtil.

## Risks
Behavior for zero, infinity, NaN, subnormal values, errno, and floating-point exceptions is entirely inherited from `fputil::logb`; this header only adds type exposure and feature gating.

## Test/build signals
Build coverage should include a translation unit that includes this header for the enabled type configuration. It is compiled only when `LIBC_TYPES_HAS_FLOAT128` is defined. Runtime tests should compare the function against libc math semantics for normal values, edge values, NaNs, infinities, signed zeros where applicable, and target rounding modes where the operation is rounding-sensitive.
