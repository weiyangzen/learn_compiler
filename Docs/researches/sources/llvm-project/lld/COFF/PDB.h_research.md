# Research: sources/llvm-project/lld/COFF/PDB.h

## Purpose
`PDB.h` declares the public COFF PDB creation and CodeView line-lookup interfaces, plus optional PDB statistics storage.

## Important APIs and Data Structures
The header declares `createPDB(COFFLinkerContext &, ArrayRef<uint8_t> sectionTable, llvm::codeview::DebugInfo *buildId)` and `getFileLineCodeView(const SectionChunk *, uint32_t addr)`. `PDBStats` records counts and sizes for global/module/public symbols, type records, TPI/IPI records, string table size, and a text report for large duplicate input type records.

## Control Flow
Callers use `createPDB` after output sections and the COFF section table are available. `getFileLineCodeView` can be used later to resolve a chunk-relative address to source file and line from CodeView data.

## Dependencies
The header uses LLVM `ArrayRef`, `StringRef`, `std::optional`, a forward declaration of `llvm::codeview::DebugInfo`, and forward declarations for `SectionChunk` and `COFFLinkerContext`.

## Integration Points
Writer/debug-directory code provides the section table and build ID to `createPDB`. Diagnostics and source-location utilities can call `getFileLineCodeView`. `COFFLinkerContext` may own `PDBStats` populated by the implementation.

## Risks
The build ID pointer is an output parameter and must refer to a valid CodeView debug directory record. Section table bytes must match the final COFF section headers. `StringRef` returned from line lookup depends on underlying debug string storage lifetime.

## Test and Build Signals
Build failures usually indicate CodeView type or signature changes. Tests should validate PDB generation and file-line lookup through the implementation in `PDB.cpp`.

