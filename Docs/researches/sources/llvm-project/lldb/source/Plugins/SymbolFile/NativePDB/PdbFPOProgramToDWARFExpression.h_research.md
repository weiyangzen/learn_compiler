# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/PdbFPOProgramToDWARFExpression.h

## Purpose
`PdbFPOProgramToDWARFExpression.h` declares the NativePDB helper that converts an FPO program assignment into DWARF expression bytes.

## Important APIs/data structures
The namespace `lldb_private::npdb` exposes `TranslateFPOProgramToDWARFExpression(llvm::StringRef program, llvm::StringRef register_name, llvm::Triple::ArchType arch_type, Stream &stream)`, returning a boolean success flag.

## Control flow
Callers pass the raw FPO program, the assignment/register name to extract, the target architecture, and an output stream. On success, the stream receives DWARF expression bytecode.

## Dependencies
The header depends on LLVM `StringRef`, LLVM target triples, and forward-declared LLDB `Stream`.

## Integration points
It is used by DWARF-location expression construction for VFrame-relative PDB variable locations.

## Risks
The API returns only `bool`, so callers receive no structured error reason. Callers must treat false as an invalid or unsupported variable location.

## Test/build signals
Build coverage comes from NativePDB location helpers. Runtime coverage comes from PDBs containing new FPO frame data and VFrame-relative locals.
