# Research: sources/llvm-project/libc/src/__support/math/modff128.h

## Purpose
Provides the inline `modff128` support entry point that splits a `float128` value into fractional and integral parts. It is compiled only when `LIBC_TYPES_HAS_FLOAT128` is defined.

## Important APIs/data structures
Exports `LIBC_INLINE constexpr float128 modff128(float128 x, float128 *iptr)`; passes `*iptr` by reference into `fputil::modf` and returns the fractional part. There are no local tables or custom structures in this header.

## Control flow
The caller-owned pointer is dereferenced immediately, then FPUtil performs the split and stores the integral part.

## Dependencies
`ManipulationFunctions.h` supplies `fputil::modf`; type headers/gates are used for bfloat16, float16, and float128 variants.

## Integration points
The header lives in `LIBC_NAMESPACE_DECL::math` and is intended to be included by the public libc math function implementation or tests for this exact entry point. It integrates by preserving the public C-family spelling while sharing the implementation with FPUtil.

## Risks
The wrapper assumes `iptr` is non-null. Signed zero, NaN payload, infinities, and exact integral values rely on the shared implementation.

## Test/build signals
Build coverage should include a translation unit that includes this header for the enabled type configuration. It is compiled only when `LIBC_TYPES_HAS_FLOAT128` is defined. Runtime tests should compare the function against libc math semantics for normal values, edge values, NaNs, infinities, signed zeros where applicable, and target rounding modes where the operation is rounding-sensitive.
