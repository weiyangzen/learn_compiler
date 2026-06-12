# Research: sources/llvm-project/libc/src/__support/math/nextdownl.h

## Purpose
Provides `nextdownl` for moving a `long double` input by one representable value in the downward direction.

## Important APIs/data structures
Exports `LIBC_INLINE constexpr long double nextdownl(long double x)` except long-double variants are non-constexpr; calls `fputil::nextupdown<true>(x)`. There are no local tables or custom structures in this header.

## Control flow
The boolean template argument to `nextupdown` selects downward stepping; no local special cases are implemented.

## Dependencies
`ManipulationFunctions.h` supplies `nextupdown`; optional type headers/gates expose bfloat16, float16, and float128 versions.

## Integration points
The header lives in `LIBC_NAMESPACE_DECL::math` and is intended to be included by the public libc math function implementation or tests for this exact entry point. It integrates by preserving the public C-family spelling while sharing the implementation with FPUtil.

## Risks
Boundary behavior around infinities, maximum finite numbers, signed zeros, and NaNs is inherited from FPUtil and should be tested for each enabled format.

## Test/build signals
Build coverage should include a translation unit that includes this header for the enabled type configuration. Runtime tests should compare the function against libc math semantics for normal values, edge values, NaNs, infinities, signed zeros where applicable, and target rounding modes where the operation is rounding-sensitive.
