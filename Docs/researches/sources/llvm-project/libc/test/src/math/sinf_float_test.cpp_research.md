# Research: sources/llvm-project/libc/test/src/math/sinf_float_test.cpp

## Purpose
This file tests the float-only internal `sincosf_float_eval` sine path, not the public `sinf` wrapper. It checks the fast evaluation path against MPFR over sampled float encodings.

## Important APIs/Data Structures
- `sinf_fast(float)` calls `LIBC_NAMESPACE::math::sincosf_float_eval::sincosf_eval</*IS_SIN*/ true>(x)`.
- `FPBits<float>` converts sampled `uint32_t` encodings to floats.
- `ASSERT_MPFR_MATCH(mpfr::Operation::Sin, ..., 3.5)` sets a 3.5 ULP threshold.

## Control Flow
The file defines a small adapter function `sinf_fast`, then `InFloatRange` samples `UINT32_MAX` with 100,000 steps. It skips NaNs and infinities and compares the internal sine approximation to MPFR.

## Dependencies
It depends on `src/__support/math/sincosf_float_eval.h`, `FPBits`, `FPMatcher`, the unit-test framework, MPFR utilities, and `hdr/stdint_proxy.h`.

## Integration Points
The test targets an internal evaluation kernel used by float trigonometric functions. It provides a lower-level signal than `sinf_test.cpp`, allowing approximate-kernel regressions to be detected separately from public API special-case handling.

## Risks
The 3.5 ULP tolerance is intentionally looser than public `sinf` accuracy tests, so this test is not a final quality gate for the public API. It does not check errno, exceptions, NaN, infinity, or rounding-mode-specific behavior.

## Test/Build Signals
Passing means the float-only sine evaluator remains within the expected approximation envelope for a broad sampled raw-bit range. Failures point to polynomial, table, or range-reduction changes inside the internal float evaluator.
