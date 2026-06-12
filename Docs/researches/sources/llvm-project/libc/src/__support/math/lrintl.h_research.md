# Research: sources/llvm-project/libc/src/__support/math/lrintl.h

## Purpose
Provides the inline `lrintl` support entry point that rounds a `long double` value to `long` using the active floating-point rounding mode.

## Important APIs/data structures
Exports `LIBC_INLINE constexpr long lrintl(long double x)` and calls `fputil::round_to_signed_integer_using_current_rounding_mode<long double, long>(x)`. There are no local tables or custom structures in this header.

## Control flow
The wrapper performs no checks itself; all range handling, invalid conversions, and rounding-mode behavior are handled by `NearestIntegerOperations`.

## Dependencies
`src/__support/FPUtil/NearestIntegerOperations.h` is the core dependency; optional type macro/type headers gate float16, float128, and bfloat16 variants.

## Integration points
The header lives in `LIBC_NAMESPACE_DECL::math` and is intended to be included by the public libc math function implementation or tests for this exact entry point. It integrates by preserving the public C-family spelling while sharing the implementation with FPUtil.

## Risks
Overflow, NaN, infinities, and exception semantics depend on the shared FPUtil conversion helper; ABI risk is the fixed return type `long`, which is platform-width dependent.

## Test/build signals
Build coverage should include a translation unit that includes this header for the enabled type configuration. Runtime tests should compare the function against libc math semantics for normal values, edge values, NaNs, infinities, signed zeros where applicable, and target rounding modes where the operation is rounding-sensitive.
