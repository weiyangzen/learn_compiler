# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/CodeViewRegisterMapping.h

## Purpose
`CodeViewRegisterMapping.h` declares helper functions that translate CodeView register identifiers into LLDB register numbers and register byte sizes.

## Important APIs/data structures
The namespace `lldb_private::npdb` exposes `GetLLDBRegisterNumber(llvm::Triple::ArchType, llvm::codeview::RegisterId)` and `GetRegisterSize(llvm::codeview::RegisterId)`.

## Control flow
Callers provide an architecture and CodeView register ID. The implementation chooses the architecture-specific mapping and returns either an LLDB register number or `LLDB_INVALID_REGNUM`. Size lookup returns zero when unsupported.

## Dependencies
The header depends on LLVM CodeView register definitions and LLVM target triples. It returns plain `uint32_t` values to avoid exposing process-specific register headers through the public NativePDB helper interface.

## Integration points
The declarations are consumed by `DWARFLocationExpression.cpp` and `PdbFPOProgramToDWARFExpression.cpp` when building LLDB-compatible DWARF expressions for PDB variable locations.

## Risks
The API does not communicate why a mapping failed; callers must treat invalid/zero as unsupported. Architecture aliases or new CodeView registers require implementation updates.

## Test/build signals
Compile-time signal is successful inclusion by NativePDB helpers. Runtime signal is correct variable-location evaluation for PDBs using CodeView register-backed storage.
