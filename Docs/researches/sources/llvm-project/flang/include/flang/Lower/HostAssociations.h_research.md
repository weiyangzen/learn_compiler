# Research: sources/llvm-project/flang/include/flang/Lower/HostAssociations.h

## Purpose
`HostAssociations.h` declares the representation and lowering hooks for variables from a host procedure that are referenced by internal procedures.

## Important APIs/Data Structures
- `HostAssociations` tracks tuple-carried local symbols and global symbols using `llvm::SetVector`.
- `addSymbolsToBind` classifies and records host-associated symbols for a host scope.
- `hostProcedureBindings` and `internalProcedureBindings` emit FIR bindings in host and internal procedures.
- `getArgumentType` returns the tuple argument type used to pass host context to internal procedures.

## Control Flow
The class first collects symbols, then host procedure lowering creates tuple-side bindings, and internal procedure lowering consumes the extra argument to recreate local symbol map entries. `empty`, `hasTupleAssociations`, and `isAssociated` provide fast state checks for callers.

## Dependencies
The header uses MLIR location/type/value forward declarations, LLVM `SetVector`, and Flang semantics/lowering forward declarations.

## Integration Points
PFT function-like units own `HostAssociations`, and lowering consults it when generating internal procedure signatures and symbol bindings. Procedure box values can also carry host context for procedure pointers.

## Risks
The tuple argument type is cached, so stale state after collection changes would be dangerous if callers mutate symbol sets late. Distinguishing tuple-carried locals from globals is important to avoid unnecessary hidden arguments or missing symbol bindings.

## Test/Build Signals
Relevant tests include internal procedures capturing host variables, module/global captures, nested internal procedures, procedure pointers with host context, and OpenMP/OpenACC code that interacts with host-associated symbols.
