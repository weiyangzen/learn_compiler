# Research: sources/llvm-project/flang-rt/lib/runtime/dot-product-integer.cpp

## Purpose
Provides exported runtime wrappers for integer and unsigned `DOT_PRODUCT` results across supported kinds.

## Important APIs/data structures
Exports `DotProductInteger1/2/4/8/16` and `DotProductUnsigned1/2/4/8/16` where 128-bit support is available. The wrappers instantiate `DotProduct<TypeCategory::Integer, KIND>` or `DotProduct<TypeCategory::Unsigned, KIND>` using `CppTypeFor`.

## Control flow
Each wrapper delegates to the shared `DotProduct` template in `dot-product.h`, passing descriptors and source location. The shared implementation validates rank-one operands and equal extents, chooses a contiguous numeric fast path when possible, or iterates by descriptor subscripts for noncontiguous/mixed cases.

## Dependencies
Includes only `dot-product.h`; all descriptor access, type dispatch, accumulation type selection, and diagnostics are implemented there.

## Integration points
Called by generated code for integer `DOT_PRODUCT`. It bridges the ABI-level runtime symbol set to the type-generic implementation.

## Risks
Integer accumulation can overflow according to the selected accumulation/result type. Mixed-kind dispatch must match Fortran result-kind rules. 128-bit integer support depends on compiler/runtime type availability.

## Test/build signals
Tests should cover all supported integer kinds, mixed kinds, negative values, overflow-edge behavior, noncontiguous sections, and mismatched vector lengths. No local build or test was run for this research note.
