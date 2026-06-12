# Research: sources/llvm-project/libc/src/__support/math/lroundf128.h

## Purpose
Provides `lroundf128` for converting a `float128` value to `long` using the C `lround` style rather than the current rounding mode. It is compiled only when `LIBC_TYPES_HAS_FLOAT128` is defined.

## Important APIs/data structures
Exports `LIBC_INLINE constexpr long lroundf128(float128 x)` and calls `fputil::round_to_signed_integer<float128, long>(x)`. There are no local tables or custom structures in this header.

## Control flow
The function is a single forwarder; tie handling and exceptional conversions are centralized in FPUtil.

## Dependencies
`NearestIntegerOperations.h` supplies `round_to_signed_integer`; feature/type headers appear for non-core formats.

## Integration points
The header lives in `LIBC_NAMESPACE_DECL::math` and is intended to be included by the public libc math function implementation or tests for this exact entry point. It integrates by preserving the public C-family spelling while sharing the implementation with FPUtil.

## Risks
Correct half-away-from-zero behavior, inexact suppression/raising policy, and overflow handling must be validated in the FPUtil helper and target libc tests.

## Test/build signals
Build coverage should include a translation unit that includes this header for the enabled type configuration. It is compiled only when `LIBC_TYPES_HAS_FLOAT128` is defined. Runtime tests should compare the function against libc math semantics for normal values, edge values, NaNs, infinities, signed zeros where applicable, and target rounding modes where the operation is rounding-sensitive.
