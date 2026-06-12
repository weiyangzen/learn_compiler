# Research: sources/llvm-project/libc/src/__support/math/nexttowardbf16.h

## Purpose
Provides `nexttowardbf16` for stepping from a `bfloat16` value toward a `long double` destination. It is compiled only when `LIBC_TYPES_HAS_FLOAT16` is defined.

## Important APIs/data structures
Exports `LIBC_INLINE bfloat16 nexttowardbf16(bfloat16 x, long double y)` except the long-double overload uses `long double` for both arguments; delegates to templated `fputil::nextafter(x, y)`. There are no local tables or custom structures in this header.

## Control flow
No local branches are present; differing argument types select the FPUtil nextafter/nexttoward behavior.

## Dependencies
`ManipulationFunctions.h` supplies the templated stepping primitive; bfloat16/float16 variants include their type support.

## Integration points
The header lives in `LIBC_NAMESPACE_DECL::math` and is intended to be included by the public libc math function implementation or tests for this exact entry point. It integrates by preserving the public C-family spelling while sharing the implementation with FPUtil.

## Risks
Precision comparison between source type and `long double` target is the sensitive area, especially equality, signed zero, NaNs, and overflow/underflow exception signaling.

## Test/build signals
Build coverage should include a translation unit that includes this header for the enabled type configuration. It is compiled only when `LIBC_TYPES_HAS_FLOAT16` is defined. Runtime tests should compare the function against libc math semantics for normal values, edge values, NaNs, infinities, signed zeros where applicable, and target rounding modes where the operation is rounding-sensitive.
