# Research: sources/llvm-project/libc/src/__support/math/cbrtbf16.h

## Purpose
Provides `math::cbrtbf16(bfloat16 x)` by reusing the float cube-root backend.

## Important APIs/Data Structures
Exports `LIBC_INLINE bfloat16 cbrtbf16(bfloat16 x)`, converting x to float, calling `math::cbrtf`, and casting the result back to bfloat16.

## Control Flow
There is no local special-case logic. All classification, approximation, and fenv behavior comes from `cbrtf`; this wrapper only performs source and result conversions.

## Dependencies
Depends on `bfloat16`, config macros, and `src/__support/math/cbrtf.h`.

## Integration Points
This links the bfloat16 cube-root function to the float implementation, reducing duplicated approximation code.

## Risks
Double rounding through float before bfloat16 is intended but should be verified against the bfloat16 specification. Any change in `cbrtf` propagates here.

## Test/Build Signals
Signals include bfloat16 cbrt tests for zeros, subnormals, normals, infinities, NaNs, negative inputs, and comparison against a correctly rounded bfloat16 reference.
