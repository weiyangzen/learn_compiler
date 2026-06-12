# Research: sources/llvm-project/libc/src/__support/math/hypotf.h

## Purpose
`sources/llvm-project/libc/src/__support/math/hypotf.h` implements `math::hypotf(float x, float y)`, computing the single-precision Euclidean norm with double-precision intermediates and hard-to-round correction. It provides a local algorithm rather than delegating to the generic hypot helper so the float result can be rounded accurately and efficiently.

## Important APIs/Data Structures
- Exported API: `LIBC_INLINE float hypotf(float x, float y)`.
- Uses `fputil::FPBits<float>` and `fputil::FPBits<double>` for classification and result-bit adjustment.
- Uses `fputil::DoubleDouble`, `fputil::exact_mult`, `fputil::multiply_add`, and `fputil::sqrt<double>` for accurate intermediate arithmetic.
- Uses `fputil::raise_except_if_required(FE_INVALID)` for signaling NaN handling.

## Control Flow
The function first checks absolute-value bit patterns for NaN or infinity. Signaling NaNs raise invalid and return quiet NaN; infinities return positive infinity; quiet NaN combinations fall back to `x + y` propagation. For finite inputs, it squares both operands exactly in double precision, uses FMA when available for the sum, and computes a double square root. Most results are returned after the double-to-float cast. For sticky-bit patterns that indicate a hard-to-round case, it recomputes error terms using FMA or double-double multiplication, determines whether the result must be nudged upward or downward, and returns the corrected float.

## Dependencies
This header depends on FPUtil environment and bit utilities, double-double arithmetic, multiply-add, sqrt, common macros, and optimization branch macros. The dependency surface is local to the listed source file and its declared includes; no project-wide behavior is inferred beyond those helper names.

## Integration Points
`hypotf.h` is the LLVM libc implementation surface for the float `hypot` entry point. It integrates with FPUtil's target-aware FMA path via `LIBC_TARGET_CPU_HAS_FMA_DOUBLE`, exception raising for signaling NaNs, and namespace/config macros used by other libc math support headers.

## Risks
The hard-to-round branch is the highest-risk code: bit masks, error signs, and FMA/non-FMA formulas must agree with IEEE rounding. Special-case handling must preserve C math semantics for infinities and NaNs. Performance risk is also present because the correction branch should remain rare; changes that broaden it could hurt common finite calls.

## Test/Build Signals
Tests should include random finite pairs compared to high-precision references, exhaustive or targeted hard-to-round cases, infinities, quiet NaNs, signaling NaNs, signed zeros, and builds with and without double FMA support. Floating-point exception tests should verify `FE_INVALID` for signaling NaNs.
