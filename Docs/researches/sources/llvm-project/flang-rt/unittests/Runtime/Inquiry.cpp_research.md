# Research: sources/llvm-project/flang-rt/unittests/Runtime/Inquiry.cpp

## Purpose
This unit test validates Flang runtime inquiry intrinsics over descriptors: `LBOUND`, `UBOUND`, `SIZE`, and `SHAPE`. It focuses on array metadata rather than element computation, especially how non-default lower bounds and integer result kinds are represented.

## Important APIs/data structures
The tests use `MakeArray<TypeCategory::Integer, 4>` from `tools.h` to construct `Descriptor` instances with rank, extents, and backing data. Runtime entry points are called through `RTNAME(LboundDim)`, `RTNAME(Lbound)`, `RTNAME(Ubound)`, `RTNAME(SizeDim)`, `RTNAME(Size)`, and `RTNAME(Shape)`. Result descriptors are made with integer kinds 1, 4, and 8, and inspected with `ZeroBasedIndexedElement`.

## Control flow
Each test constructs a small two-dimensional integer array, adjusts lower bounds, invokes the runtime intrinsic, and checks returned scalar values or populated result descriptors. `LboundDim` and `SizeDim` return scalars directly. Whole-array forms receive a preallocated descriptor buffer and fill one element per dimension.

## Dependencies
The file depends on `flang/Runtime/inquiry.h`, `flang-rt/runtime/type-code.h`, `tools.h`, and gtest. It assumes `Descriptor::GetDimension`, lower-bound mutation, and element access helpers work as the rest of the runtime tests expect.

## Integration points
These tests verify the ABI-facing runtime functions used by lowered Fortran inquiry intrinsics. They also exercise descriptor rank, lower-bound, extent, and type-code semantics shared by many other intrinsic implementations.

## Risks
Kind conversion can silently wrap, shown by the `UBOUND(..., KIND=1)` expectation for a lower bound of 1000. Changes in descriptor default lower bounds, result allocation expectations, or one-based Fortran dimension numbering would break these tests.

## Test/build signals
Passing gtest cases signal that inquiry entry points return correct bounds, sizes, and shapes across result integer kinds. Failures point to descriptor metadata interpretation, kind-specific stores, or dimension-index translation bugs.
