# Research: sources/llvm-project/flang/include/flang/Lower/Mangler.h

## Purpose
`Mangler.h` declares utilities that convert Fortran semantic entities and compiler-generated artifacts into unique internal names, and recover demangled source names when possible.

## Important APIs/Data Structures
- `ScopeBlockIdMap` maps semantic scopes to block ids used in scoped names.
- `mangleName` overloads handle symbols, derived type specs, and compiler-generated names under a scope.
- `demangleName` recovers a bare original name from an internal name.
- `mangleArrayLiteral` overloads create names for constant array literals, including character and derived constants.
- `globalNamelistDescriptorName` and `getRecordTypeFieldName` produce specialized global/record names.

## Control Flow
Most logic is implemented elsewhere. Inline overloads for array literals compute byte size, shape, type category, kind, character length, or derived record name before delegating to the generic `mangleArrayLiteral`.

## Dependencies
The header depends on evaluate constants, FIR record types, MLIR builtin types, LLVM string refs/dense maps, and semantic symbol/scope/type declarations.

## Integration Points
Lowering and FIR global generation use these names for symbols, module entities, block-scoped entities, constants, namelist descriptors, and record fields. The `Underscoring` lowering option affects external symbol naming through the `underscoring` parameter.

## Risks
Name stability is critical for ABI, module interoperability, and debug expectations. Private derived-type component fields need mangling to avoid clashes in extensions. Array literal names depend on size/shape/type parameters and must stay collision-resistant.

## Test/Build Signals
Tests should cover module/procedure/block scopes, external names with and without underscoring, private record fields, derived type literals, character literal lengths, namelist descriptors, and demangling behavior.
