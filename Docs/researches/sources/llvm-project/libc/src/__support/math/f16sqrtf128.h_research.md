# Research: sources/llvm-project/libc/src/__support/math/f16sqrtf128.h

## Purpose
This header provides the inline libc support implementation for `f16sqrtf128`. It is a narrow adapter around `fputil::sqrt<float16>`: it computes a square root in the support layer and returns `float16`. The file exists so the public math entry point can include a small, type-specific implementation without duplicating the generic floating-point arithmetic core.

## Important APIs/Data Structures
- Exported API: `LIBC_INLINE float16 f16sqrtf128(float128 x)` in `LIBC_NAMESPACE_DECL::math`.
- Signature details: parameters are `float128 x` and the result type is `float16`; the final result is rounded to `float16`.
- Core primitive: `fputil::sqrt<float16>`, which owns IEEE behavior, rounding, NaN/Inf propagation, and exception-sensitive arithmetic details.
- Conditional availability: compiled only when `_Float16` support is enabled; compiled only when `float128` support is enabled.

## Control Flow
The function has intentionally flat control flow: after any compile-time feature guard, it forwards its arguments directly to the FPUtil primitive and returns the result. There are no local lookup tables, fallback branches, or special-case bit tests in this wrapper; all numeric edge cases are delegated to FPUtil.

## Dependencies
Includes: "include/llvm-libc-macros/float16-macros.h", "include/llvm-libc-types/float128.h", "src/__support/FPUtil/sqrt.h", "src/__support/common.h", "src/__support/macros/config.h".
Observed FPUtil calls: `fputil::sqrt`.

## Integration Points
This file is consumed by libc math entry points that need the C23/TS half-precision arithmetic helper with this exact spelling. It integrates with the generic add/sub, mul, div, sqrt, or FMA support headers rather than with the exponential approximation tables in neighboring files.

## Risks
The wrapper is small, so most risk is in type gating and the called primitive. A wrong macro guard can expose a symbol on targets without `float16` or `float128`; a wrong primitive template argument would silently change rounding precision. Because there is no local special-case handling, conformance depends on FPUtil remaining correct for signed zeros, NaNs, infinities, exceptions, and active rounding modes.

## Test/Build Signals
Build coverage should verify that this header compiles both when its feature macros are enabled and when the symbol is excluded. Runtime tests should compare representative normal, subnormal, zero, infinite, NaN, and rounding-mode cases against the corresponding libc contract, with special attention to exact `float16` rounding.
