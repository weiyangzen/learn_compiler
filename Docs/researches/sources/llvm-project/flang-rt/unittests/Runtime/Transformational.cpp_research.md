# Research: sources/llvm-project/flang-rt/unittests/Runtime/Transformational.cpp

## Purpose
This file tests transformational intrinsic runtime entry points, including Bessel sequence generation, circular/end-off shifts, `PACK`, `SPREAD`, `TRANSPOSE`, `UNPACK`, and shallow copying.

## Important APIs/data structures
The file uses `BesselFuncType`, `BesselX0FuncType`, `CppTypeFor`, `MakeArray`, `Descriptor`, `StaticDescriptor`, `TypeCode`, and many `RTNAME` calls: `BesselJn_*`, `BesselJnX0_*`, `BesselYn_*`, `BesselYnX0_*`, `Cshift`, `CshiftVector`, `Eoshift`, `EoshiftVector`, `Pack`, `Spread`, `Transpose`, `Unpack`, `ShallowCopy`, and `ShallowCopyDirect`.

## Control flow
Template helpers run Bessel tests for available real kinds and compare descriptor results with tolerances. Array transformation tests construct inputs with deliberately non-default lower bounds, call the runtime intrinsic, check result descriptors and values, and destroy results. Shallow-copy tests verify allocation, lower-bound normalization or preservation, data copying, and direct reuse of preallocated storage.

## Dependencies
Dependencies include `flang/Runtime/transformational.h`, `tools.h`, type-code headers, `flang/Common/float128.h`, gtest, and `<vector>`. Extended precision Bessel and transpose tests are conditional on feature macros.

## Integration points
The file validates runtime implementations used by lowered Fortran transformational intrinsics. It covers descriptor allocation, lower-bound conventions, scalar versus array arguments, masks, boundary values, vector-specific fast paths, and element length preservation.

## Risks
Transformational intrinsics combine shape logic with element movement, so dimension numbering and lower-bound normalization are common risk areas. Bessel tolerances and extended precision support are platform-sensitive. `ShallowCopyDirect` must not reallocate when reusing a valid result buffer.

## Test/build signals
Passing tests indicate the runtime can build correct result descriptors and move or compute elements for a broad set of transformations. Failures usually reveal shape construction, indexing, optional argument, or platform math issues.
