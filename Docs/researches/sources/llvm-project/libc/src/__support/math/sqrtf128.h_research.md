# Research: sources/llvm-project/libc/src/__support/math/sqrtf128.h

## Purpose
implements correctly rounded `sqrtf128` for LLVM libc `float128` using integer arithmetic and explicit rounding correction when `LIBC_TYPES_HAS_FLOAT128` is available.

## Important APIs/Data Structures
The public API is `math::sqrtf128(float128)`. Internal helpers include `sqrtf128_internal::prod_hi` specializations for high-half products, `rsqrt_newton_raphson`, `rsqrt_approx`, and the `RSQRT_COEFFS` tables selected by `LIBC_MATH_HAS_SMALL_TABLES`.

- Includes: `"include/llvm-libc-types/float128.h"`, `"src/__support/CPP/bit.h"`, `"src/__support/FPUtil/FEnvImpl.h"`, `"src/__support/FPUtil/FPBits.h"`, `"src/__support/FPUtil/rounding_mode.h"`, `"src/__support/common.h"`, `"src/__support/macros/optimization.h"`, `"src/__support/uint128.h"`.
- Visible symbols detected in this file: `prod_hi`, `rsqrt_newton_raphson`, `RSQRT_COEFFS`, `rsqrt_approx`, `sqrtf128`, `RSQRT_2`.
- Feature/config gates present: `LIBC_TYPES_HAS_FLOAT128`, `LIBC_MATH_HAS_SMALL_TABLES`.

## Control Flow
The implementation classifies special values, normalizes the mantissa/exponent into a reduced interval, approximates reciprocal square root, refines it with Newton steps, forms a candidate square root, then performs an exact residual-based rounding correction for the current rounding mode.

## Dependencies
It depends on `float128`, 128-bit integer support, `FPBits`, fenv/rounding helpers, `cpp::bit_cast`, and optimization macros. The small-table and full-table polynomial paths are compile-time alternatives.

## Integration Points
This is the float128-specific sqrt backend for libc math entrypoints; unlike the simpler wrappers, it does not delegate to generic `fputil::sqrt` and owns the format-specific algorithm.

## Risks
High risk areas are 128-bit product carry handling, subnormal normalization, exact-tie and directed-rounding corrections, feature-gated compilation, and the currently disabled `FE_INEXACT` raise noted in the source.

## Test/Build Signals
Build signals include float128-enabled builds and table-configuration builds. Test signals should include MPFR/CORE-MATH comparisons, all rounding modes, special values, subnormals, exact squares, and residual rounding boundaries.
