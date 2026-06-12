# Research: sources/llvm-project/flang/include/flang/Optimizer/Support/TypeCode.h

## Purpose
`TypeCode.h` maps FIR/Fortran intrinsic category bit widths to CFI type codes from `ISO_Fortran_binding.h`.

## Important APIs/data structures
Inline functions are `characterBitsToTypeCode`, `complexBitsToTypeCode`, `integerBitsToTypeCode`, `logicalBitsToTypeCode`, `realBitsToTypeCode`, and `derivedToTypeCode`. They return `CFI_type_*` constants for supported bit widths.

## Control flow
Each function uses a `switch` over bit width and returns the corresponding CFI type code. Unsupported bit widths call `llvm_unreachable`.

## Dependencies
It depends on Flang's ISO Fortran binding wrapper and LLVM error handling.

## Integration points
Runtime descriptor construction and C interoperability lowering use these mappings to populate type metadata compatible with the Fortran runtime ABI.

## Risks
Unsupported or newly introduced kinds must be added here or lowering may hit `llvm_unreachable`. Comments note ambiguity for bfloat complex/real mappings, which is an ABI-sensitive area.

## Test/build signals
Tests should check all supported character, complex, integer, logical, real, and derived mappings. Runtime descriptor tests are useful integration coverage.
