# Research: sources/llvm-project/libc/src/__support/math/acoshf16.h

## Purpose
`acoshf16.h` implements inline `math::acoshf16(float16)` when `LIBC_TYPES_HAS_FLOAT16` is available. It returns half-precision inverse hyperbolic cosine using float arithmetic and the shared float logarithm helper.

## Important APIs/Data Structures
The API is `LIBC_INLINE constexpr float16 acoshf16(float16 x)`. It defines an `ExceptValues<float16, 2>` table for hard rounding cases, uses `FPBits<float16>` for classification, and calls `acoshf_internal::log_eval` for the logarithmic formula.

## Control Flow
The function first handles NaN and infinity. Signaling NaNs raise invalid; negative infinity is a domain error; positive infinity returns itself. Values less than `1` raise domain/invalid; exact `1` returns signed zero. After exception-table lookup, inputs in `[1, 1.25)` use a Taylor-style `sqrt(2*delta) * P(delta)` approximation. Larger finite inputs use `acosh(x) = log(x + sqrt(x^2 - 1))`.

## Dependencies
The header is guarded by the float16 macro include and depends on `acoshf_utils.h`, FP environment support, FP bit utilities, polynomial evaluation, casting, exception-value tables, multiply-add, sqrt, config, and optimization macros.

## Integration Points
The CMake target is `acoshf16`. It shares `log_eval` and constants with `acoshf`, `asinhf`, and `asinhf16`.

## Risks
Near `x = 1`, cancellation makes the Taylor path important; changing the threshold or coefficients can produce visible half-precision ULP errors. Domain behavior for negative infinity differs from positive infinity and must remain explicit. The function is conditionally compiled, so stale dependencies may only surface in float16 builds.

## Test/Build Signals
Signals include exhaustive half-input testing where feasible, focused tests for `[1, 1.25)`, exception-table values, exact `1`, below-domain values, infinities, signaling NaNs, and builds with `LIBC_TYPES_HAS_FLOAT16`.
