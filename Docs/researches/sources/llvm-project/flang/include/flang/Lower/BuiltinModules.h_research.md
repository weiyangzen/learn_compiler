# Research: sources/llvm-project/flang/include/flang/Lower/BuiltinModules.h

## Purpose
This small header records lowering-visible information about builtin derived types defined by Flang module files. Its current role is to share the field name used for C pointer-like builtin types.

## Important APIs/Data Structures
`Fortran::lower::builtin::cptrFieldName` is a constexpr string with value `__address`, representing the address field of `__builtin_c_f_pointer` and `__builtin_c_ptr` types.

## Control Flow
There is no runtime control flow. Lowering code includes the header and uses the constexpr field name when manipulating builtin C pointer derived type records.

## Dependencies
The header has no external includes beyond include guards.

## Integration Points
Type conversion, component access, or intrinsic/module lowering that needs to address the storage field of builtin C pointer records should use this constant rather than duplicating the string.

## Risks
The constant must match the builtin module definitions. A mismatch would break lowering of C interoperability pointer types by generating incorrect record field lookups.

## Test/Build Signals
Tests should cover lowering of `C_PTR`, `C_FUNPTR`, and `C_F_POINTER`-related operations that access the builtin address field.
