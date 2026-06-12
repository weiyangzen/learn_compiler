# Research: sources/llvm-project/libc/src/__support/math/nearbyintf128.h

## Purpose
Provides `nearbyintf128` for rounding a `float128` value to an integral-valued floating result using the current rounding mode. It is compiled only when `LIBC_TYPES_HAS_FLOAT128` is defined.

## Important APIs/data structures
Exports `LIBC_INLINE constexpr float128 nearbyintf128(float128 x)`; delegates to `fputil::round_using_current_rounding_mode(x)`. There are no local tables or custom structures in this header.

## Control flow
Single-call wrapper with no local special-case handling; the shared helper is responsible for respecting the current rounding mode and nearbyint exception policy.

## Dependencies
`NearestIntegerOperations.h` provides `round_using_current_rounding_mode`; type headers/gates are present for non-default formats.

## Integration points
The header lives in `LIBC_NAMESPACE_DECL::math` and is intended to be included by the public libc math function implementation or tests for this exact entry point. It integrates by preserving the public C-family spelling while sharing the implementation with FPUtil.

## Risks
The key risk is accidentally inheriting `rint`-like inexact exception behavior rather than `nearbyint` semantics; tests should cover all rounding modes and special values.

## Test/build signals
Build coverage should include a translation unit that includes this header for the enabled type configuration. It is compiled only when `LIBC_TYPES_HAS_FLOAT128` is defined. Runtime tests should compare the function against libc math semantics for normal values, edge values, NaNs, infinities, signed zeros where applicable, and target rounding modes where the operation is rounding-sensitive.
