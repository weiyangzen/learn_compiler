# Research: sources/llvm-project/flang-rt/lib/runtime/dot-product.h

## Purpose
Implements the shared type-generic `DOT_PRODUCT` runtime algorithm for logical, integer, real, and complex result categories.

## Important APIs/data structures
Defines `Accumulator<RCAT, RKIND, XT, YT>`, `DoDotProduct`, and `DotProduct<RCAT, RKIND>`. Uses `Descriptor`, `Terminator`, `CppTypeFor`, `AccumulationType`, `ApplyType`, and `GetResultType`. Complex handling uses `rtcmplx::conj` on the first operand.

## Control flow
`DotProduct::operator()` creates a `Terminator`, handles same-type shortcuts, obtains operand category/kind metadata, and dispatches through nested `ApplyType` functors. `DoDotProduct` enforces rank-one and equal extents. Contiguous nonlogical vectors use pointer iteration and an accumulation variable; complex accumulation conjugates `x`. Noncontiguous, heterogeneous, and logical cases use descriptor subscripts and `Accumulator`.

## Dependencies
Includes descriptor, terminator, tools, float128 support, cpp-type, reduction types, and standard float/int headers.

## Integration points
Included by dot-product wrapper translation units for complex, integer, and real/logical exported symbols. It is the central implementation behind generated Fortran `DOT_PRODUCT` runtime calls.

## Risks
Type dispatch must reject invalid combinations while accepting legal mixed kinds. Complex semantics differ from `MATMUL` because the first operand is conjugated. Contiguous fast paths rely on byte stride matching the C++ element type. Floating/integer accumulation precision and overflow behavior are sensitive to `AccumulationType`.

## Test/build signals
Tests should cover type combinations, rank/extent errors, contiguous and strided descriptors, complex conjugation, logical semantics, and all supported result kinds. No local build or test was run for this research note.
