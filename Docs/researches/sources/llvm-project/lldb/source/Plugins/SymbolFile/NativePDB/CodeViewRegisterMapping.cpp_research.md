# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/CodeViewRegisterMapping.cpp

## Purpose
`CodeViewRegisterMapping.cpp` maps CodeView register IDs to LLDB register numbers and reports register byte sizes. NativePDB uses this when translating CodeView variable locations and FPO programs into LLDB/DWARF expression form.

## Important APIs/data structures
The file defines static register lookup tables for ARM64, x86, and x86_64. `GetLLDBRegisterNumber` selects a table based on `llvm::Triple::ArchType` and returns an LLDB register enum or `LLDB_INVALID_REGNUM`. `GetRegisterSize` returns byte sizes for common x86/x64 GPR and SIMD register IDs.

## Control flow
Register translation switches on architecture. For each supported architecture, it bounds-checks the CodeView numeric register ID before indexing the table. x86 has extra handling for register IDs outside the compact table, including `MXCSR` and bound registers. Unsupported architectures and unmapped IDs return invalid.

`GetRegisterSize` switches directly on CodeView register IDs and returns 1, 2, 4, 8, or 16 bytes for supported registers, otherwise zero.

## Dependencies
The implementation depends on `CodeViewRegisterMapping.h`, LLDB register enum headers for ARM64 and x86, LLDB invalid register constants, LLVM CodeView register IDs, and LLVM target triples.

## Integration points
It is used by NativePDB DWARF-location generation and FPO program translation. Its output register numbers are consumed by `DWARFExpression` evaluation through `eRegisterKindLLDB`.

## Risks
The mapping tables are positional and must stay aligned with CodeView enum numeric values. Missing or invalid entries produce unavailable variable locations. `GetRegisterSize` is incomplete for many architectures/register classes, which affects composite enregistered values.

## Test/build signals
Tests should validate representative x86, x86_64, and ARM64 register translations, invalid ID bounds handling, and register sizes for subfield/composite variable locations. Architecture-specific PDB variable-location tests provide end-to-end coverage.
