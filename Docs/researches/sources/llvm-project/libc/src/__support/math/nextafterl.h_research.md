# Research: sources/llvm-project/libc/src/__support/math/nextafterl.h

## Purpose
Provides `nextafterl` for returning the next representable `long double` value after `x` in the direction of `y`.

## Important APIs/data structures
Exports `LIBC_INLINE constexpr long double nextafterl(long double x, long double y)` except `nextafterl` is non-constexpr; delegates to `fputil::nextafter(x, y)`. There are no local tables or custom structures in this header.

## Control flow
The wrapper directly returns the FPUtil result; all comparisons, bit stepping, and exception handling are centralized.

## Dependencies
`ManipulationFunctions.h` is the main dependency; specialized type headers and feature macros expose bfloat16, float16, and float128 builds.

## Integration points
The header lives in `LIBC_NAMESPACE_DECL::math` and is intended to be included by the public libc math function implementation or tests for this exact entry point. It integrates by preserving the public C-family spelling while sharing the implementation with FPUtil.

## Risks
Correctness depends on shared handling for signed zero, NaN propagation, infinities, and raising underflow/overflow when crossing finite limits.

## Test/build signals
Build coverage should include a translation unit that includes this header for the enabled type configuration. Runtime tests should compare the function against libc math semantics for normal values, edge values, NaNs, infinities, signed zeros where applicable, and target rounding modes where the operation is rounding-sensitive.
