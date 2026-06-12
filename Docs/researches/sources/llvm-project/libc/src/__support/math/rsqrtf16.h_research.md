# Research: sources/llvm-project/libc/src/__support/math/rsqrtf16.h

## Purpose
`rsqrtf16.h` implements the optional half-precision reciprocal square root helper `rsqrtf16(float16 x)`. It mirrors the float behavior while using a float intermediate and half-specific post-corrections.

## Important APIs/Data Structures
The public API is `LIBC_INLINE constexpr float16 rsqrtf16(float16 x)`, compiled only under `LIBC_TYPES_HAS_FLOAT16`. It uses `FPBits<float16>`, casts to `float`, computes `1.0f / sqrt(float(x))`, and corrects two mantissa patterns before casting back to `float16`.

## Control Flow
The function classifies zero, NaN, infinity, and negative inputs first. Positive finite nonzero values use the float square-root path; specific half mantissas `0x011F` and `0x0313` receive tiny FMA-based nudges to ensure correct half rounding.

## Dependencies
Dependencies are float16 macros, `FEnvImpl`, `FPBits`, manipulation and cast helpers, `multiply_add`, `sqrt`, and optimization macros.

## Integration Points
It is the half-precision sibling of `rsqrtf` and shares FPUtil classification and square-root infrastructure. The file participates only in builds with half type support.

## Risks
The targeted correction table is small and easy to break if the approximation path changes. Returning zero for positive infinity uses `FPBits::zero()` without preserving a negative sign because negative infinity is handled as invalid before that branch.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Half exhaustive tests are practical and should verify all finite half inputs, special cases, and the two corrected mantissa patterns under all supported rounding modes.
