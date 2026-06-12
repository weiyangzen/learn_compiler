# Research: sources/llvm-project/flang-rt/unittests/Runtime/TypeCode.cpp

## Purpose
This file tests mapping from Flang runtime complex type categories and kinds to CFI type codes.

## Important APIs/data structures
The test defines `ComplexTypeMapping` pairs of Fortran kind and expected `Fortran::ISO::CFI_type_t`. It constructs `TypeCode(TypeCategory::Complex, kind)`, checks `raw()`, `IsComplex()`, and `GetCategoryAndKind()`.

## Control flow
A single test iterates over complex kinds 2, 3, 4, 8, 10, and 16, comparing each runtime type code against the expected CFI complex type and decoded category/kind.

## Dependencies
Dependencies include `flang-rt/runtime/type-code.h` and gtest.

## Integration points
Type-code mapping is foundational for descriptors, runtime dispatch, and C interoperability. These checks specifically protect newer or less common complex kinds such as half, bfloat, extended double, and float128 complex.

## Risks
If platform support or CFI enum values change, expectations must stay aligned. Incorrect mappings would affect descriptor construction and any runtime path that dispatches by `TypeCode`.

## Test/build signals
Passing the test signals that complex type-code construction and decoding are internally consistent for all listed kinds.
