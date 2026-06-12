# Research: sources/llvm-project/flang-rt/unittests/Evaluate/reshape.cpp

## Purpose
Executable non-gtest unit test for the runtime implementation of the Fortran `RESHAPE` transformational intrinsic.

## Important APIs/data structures
Uses runtime `Descriptor`, `StaticDescriptor`, `SubscriptValue`, `TypeCategory`, and `RTNAME(Reshape)`. Test descriptors represent a 3-D integer source, a rank-1 shape array, a 3-D pad array, an order array, and an allocatable rank-2 result.

## Control flow
`main` creates and allocates a 2x3x4 integer source with values 0 through 23, defines shape `[8, 4]`, pad values 24 through 31, and order `[1, 2]`. It calls `Reshape`, checks result descriptor metadata, then verifies both linear offsets and two-dimensional subscripts contain 0 through 31.

## Dependencies
Includes runtime descriptor support, `flang/Runtime/transformational.h`, and `flang/Testing/testing.h`.

## Integration points
Built by the Evaluate CMake file as a non-gtest executable. It exercises descriptor allocation and the public runtime entry point used by lowered Fortran reshape expressions.

## Risks
Reshape behavior depends on descriptor extents, element byte sizes, pad consumption, order handling, and one-based subscript addressing. The test covers a compact normal case but not malformed shape/order inputs.

## Test/build signals
Pass/fail is reported through `testing::Complete`; build requires `flang_rt.runtime.unittest`.
