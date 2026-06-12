# Research: sources/llvm-project/flang/include/flang/Runtime/reduce.h

## Purpose
Declares runtime APIs for the Fortran 2023 `REDUCE` transformational intrinsic, supporting user-supplied reduction operations across intrinsic, character, and derived types.

## Important APIs/Data Structures
- Operation callback aliases: `ReferenceReductionOperation<T>`, `ValueReductionOperation<T>`, `ReductionCharOperation<CHAR>`, and `ReductionDerivedTypeOperation`.
- Typed scalar and `Dim` result APIs for integer, unsigned, real, complex, and logical categories.
- Character APIs: `ReduceChar1/2/4` and `ReduceCharacter1/2/4Dim`.
- Derived-type APIs: `ReduceDerivedType` and `ReduceDerivedTypeDim`.
- Common optional inputs: `mask`, `identity`, and `ordered`.

## Control Flow
Lowering selects a typed entry based on result type and whether the user operation takes values or references. Total reductions return scalars or hidden results; `Dim` reductions establish descriptor results. Runtime iterates array elements in ordered or potentially unordered mode, applies masks, uses identity values when provided, and calls the supplied operation.

## Dependencies
Includes float128/uint128 support, `cpp-type.h`, `entry-names.h`, `<complex>`, and `<cstdint>`.

## Integration Points
Integrated with procedure lowering for user reduction operations, descriptor-based array traversal, optional `DIM`, `MASK`, `IDENTITY`, and `ORDERED` arguments, and type mapping for all supported Fortran categories.

## Risks
Callback ABI correctness is critical, especially for character hidden results and derived-type hidden results. Ordered versus unordered semantics can affect non-associative operations. Identity absence on empty reductions, masks, and descriptor result allocation are high-risk edge cases.

## Test/Build Signals
Tests should cover value and reference callbacks, all supported categories, `DIM` and no-`DIM`, masks, identities, empty arrays, ordered false/true behavior, character lengths, derived-type operations, and extended kinds gated by platform support.
