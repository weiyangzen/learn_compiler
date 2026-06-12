# Research: sources/llvm-project/flang/include/flang/Support/default-kinds.h

## Purpose
Defines default intrinsic kind configuration and the constant subscript type used by compile-time folding.

## Important APIs/Data Structures
`ConstantSubscript` is `std::int64_t`. `IntrinsicTypeDefaultKinds` stores defaults for integer, subscript integer, size integer, real, double precision, quad precision, character, and logical kinds. It exposes setters for each and `GetDefaultKind(TypeCategory)`.

## Control Flow
Setters update configured kind values and return `*this`; getters read stored values. The constructor supplies defaults matching current Flang assumptions.

## Dependencies
Depends on `Fortran.h` for `TypeCategory` and standard fixed-width integers.

## Integration Points
`SemanticsContext` holds an `IntrinsicTypeDefaultKinds` reference and uses it to create default numeric/logical types and evaluate kind-dependent behavior.

## Risks
Comments note default integer/logical/real storage assumptions. Changing defaults affects type resolution, folding, ABI expectations, and tests.

## Test/Build Signals
Tests should cover compiler flags that alter default kinds, kind inquiry behavior, default type creation, and folding of bounds/subscripts/lengths.
