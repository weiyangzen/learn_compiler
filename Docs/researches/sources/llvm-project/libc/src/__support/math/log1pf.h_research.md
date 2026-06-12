# Research: sources/llvm-project/libc/src/__support/math/log1pf.h

## Purpose
Implements `math::log1pf(float)` as a correctly rounded single-precision `log(1 + x)` routine using a small-input polynomial and the shared single-precision logarithm evaluation path for larger inputs.

## Important APIs/data structures
The exported API is `LIBC_INLINE float log1pf(float x)`. It uses `FPBits<float>` for classification, bit-pattern switch tables for hard-to-round exceptions, a degree-8 double-precision polynomial for `|x| <= 2^-6`, and `acoshf_internal::log_eval(xd + 1.0)` for the general path.

## Control flow
The function masks off the sign to classify by magnitude. For small inputs it checks hard-to-round bit patterns, evaluates a double polynomial for `log(1+x)`, and casts to float. For `|x| >= 1`, it handles `x == -1`, `x < -1`, infinities, and NaNs with errno/fenv behavior, then filters additional hard-to-round positive cases. All remaining values compute `log(double(x) + 1.0)` through `acoshf_internal::log_eval`.

## Dependencies
It depends on FPUtil fenv, FMA, bit, polynomial, exception-value, and multiply-add helpers, plus CPU feature macros and `acoshf_utils.h` for the reusable log evaluator.

## Integration points
This header is the float `log1p` implementation front end and integrates with the RLIBM-style `logf` machinery indirectly through `acoshf_internal::log_eval`. It is sensitive to `LIBC_TARGET_CPU_HAS_FMA_DOUBLE` and `LIBC_MATH_HAS_SKIP_ACCURATE_PASS`.

## Risks
The exactness claim for `double(x) + 1.0` over the middle range is central. Missing an exception bit pattern or misclassifying negative values around `-1` would cause incorrect rounding or incorrect domain/pole signaling.

## Test/build signals
Tests should cover all rounding modes, small values near zero, `x == -1`, just below `-1`, large positive floats, infinities, quiet/signaling NaNs, and the listed hard-to-round bit patterns for both FMA and non-FMA builds.
