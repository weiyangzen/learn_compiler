# Research: sources/llvm-project/flang-rt/lib/runtime/dot-product-complex.cpp

## Purpose
Provides exported runtime wrappers for `DOT_PRODUCT` returning complex results.

## Important APIs/data structures
Exports `RTDEF(CppDotProductComplex4)`, `RTDEF(CppDotProductComplex8)`, `RTDEF(CppDotProductComplex10)`, and `RTDEF(CppDotProductComplex16)` where supported by the type system. Each wrapper writes the result by reference using `CppTypeFor<TypeCategory::Complex, KIND>` and delegates to `DotProduct<TypeCategory::Complex, KIND>`.

## Control flow
The wrappers are thin: construct the appropriate `DotProduct` template specialization with descriptors `x` and `y`, source file, and source line, then assign the returned value into the caller-provided result object.

## Dependencies
Includes `dot-product.h`, which provides all validation, type dispatch, contiguous fast paths, noncontiguous iteration, and complex conjugation of the first operand.

## Integration points
Called by generated Fortran code for complex `DOT_PRODUCT`. The by-reference result interface matches C++ ABI needs for complex values in runtime calls.

## Risks
Correctness depends on `dot-product.h` using the conjugate of the first complex argument. ABI and kind availability for complex kind 10/16 can vary by platform. Mixed operand types must be accepted or rejected consistently through template dispatch.

## Test/build signals
Tests should compare complex dot products against expected conjugated products for all enabled kinds, including noncontiguous sections and mixed operand kinds. No local build or test was run for this research note.
