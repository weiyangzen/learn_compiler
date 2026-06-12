# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/DWARFLocationExpression.h

## Purpose
`DWARFLocationExpression.h` declares NativePDB helpers that create `DWARFExpression` objects from CodeView location forms. It is the public boundary between PDB symbol parsing and LLDB's expression evaluator.

## Important APIs/data structures
`MemberValLocation` records a register ID, register offset, and whether the value is directly in a register. Public factory functions create enregistered, register-relative, register-relative indirect, VFrame-relative, VFrame-relative indirect, global, constant, and composite enregistered location expressions.

## Control flow
Callers parse CodeView symbol records, choose the factory matching the storage form, and receive either a `DWARFExpression` or an `Expected<DWARFExpression>` for constant expressions that can fail during type analysis.

## Dependencies
The header depends on LLDB forward declarations, LLVM `ArrayRef`, CodeView register/type IDs, LLVM `Error`, and standard maps. It forward-declares `DWARFExpression`, `ModuleSP`, `APSInt`, and PDB `TpiStream` dependencies.

## Integration points
The helpers are used primarily by `PdbUtil.cpp` during variable-location construction and by any NativePDB code that needs to express CodeView locations in LLDB's common location format.

## Risks
The API leaves validation to implementation; callers should handle invalid expressions and `Expected` errors. Composite location creation mutates/uses offset-to-size information and depends on accurate CodeView defrange data.

## Test/build signals
Build validation is inclusion by NativePDB sources. Runtime validation comes from local, global, optimized, and composite PDB variable evaluation tests.
