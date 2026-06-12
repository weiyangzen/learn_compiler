# Research: sources/llvm-project/libc/src/__support/math/lroundl.h

## Purpose
Provides `lroundl` for converting a `long double` value to `long` using the C `lround` style rather than the current rounding mode.

## Important APIs/data structures
Exports `LIBC_INLINE constexpr long lroundl(long double x)` and calls `fputil::round_to_signed_integer<long double, long>(x)`. There are no local tables or custom structures in this header.

## Control flow
The function is a single forwarder; tie handling and exceptional conversions are centralized in FPUtil.

## Dependencies
`NearestIntegerOperations.h` supplies `round_to_signed_integer`; feature/type headers appear for non-core formats.

## Integration points
The header lives in `LIBC_NAMESPACE_DECL::math` and is intended to be included by the public libc math function implementation or tests for this exact entry point. It integrates by preserving the public C-family spelling while sharing the implementation with FPUtil.

## Risks
Correct half-away-from-zero behavior, inexact suppression/raising policy, and overflow handling must be validated in the FPUtil helper and target libc tests.

## Test/build signals
Build coverage should include a translation unit that includes this header for the enabled type configuration. Runtime tests should compare the function against libc math semantics for normal values, edge values, NaNs, infinities, signed zeros where applicable, and target rounding modes where the operation is rounding-sensitive.
