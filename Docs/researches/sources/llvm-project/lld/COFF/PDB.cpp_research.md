# Research: sources/llvm-project/lld/COFF/PDB.cpp

## Purpose
`PDB.cpp` creates and populates Microsoft PDB debug databases for COFF links. It merges CodeView type and symbol information, builds DBI/TPI/IPI/GSI streams, writes module records, imports, publics, section maps, named streams, natvis sources, and provides CodeView line lookup for diagnostics.

## Important APIs and Data Structures
The public APIs are `createPDB` and `getFileLineCodeView`. Internal core types are `PDBLinker`, `DebugSHandler`, `UnrelocatedFpoData`, and `UnrelocatedDebugSubsection`. Important methods include `initialize`, `addObjectsToPDB`, `addDebug`, `addDebugSymbols`, `analyzeSymbolSubsection`, `writeSymbolRecord`, `writeAllModuleSymbolRecords`, `addPublicsToPDB`, `addImportFilesToPDB`, `addSections`, `addNatvisFiles`, `addNamedStreams`, `commit`, and `collectStats`.

## Control Flow
`createPDB` constructs a `PDBLinker`, initializes the MSF/PDB streams and build ID, adds object modules, merges type dependencies and object debug info, adds import modules, section contributions, natvis/named streams, public symbols, commits the PDB to disk, copies the generated GUID into the build ID, and records summary stats. Debug symbol processing is two-pass: `DebugSHandler` first analyzes `.debug$S` subsections, relocations, string table references, checksums, lines, inlinee lines, and frame data; module symbols are then written through callbacks while remapping type indices and relocating records. Public/global records are added to GSI as needed. `getFileLineCodeView` searches debug line subsections by SECREL relocations and returns file/line information for a chunk address.

## Dependencies
The implementation depends heavily on LLVM CodeView, PDB Native builders, MSF builders, COFF object structures, LLD debug type merging, chunks, symbols, writer layout, timers, paths, CRC, and raw streams. It consumes `COFFLinkerContext` configuration for PDB path/page size/source path, debug ghashes, warnings, summaries, machine type, natvis files, named streams, and output sections.

## Integration Points
`InputFiles.cpp` supplies object debug chunks, `TpiSource`s, PDB type-server inputs, PCH state, and module DBI pointers. Writer/layout supplies section tables and output-section indices. The build ID in the PE debug directory is updated with the committed PDB GUID. Import files get synthetic PDB modules. Map/diagnostic paths can use `getFileLineCodeView` for source location lookup.

## Risks
PDB compatibility is highly sensitive: path absolutization, hardcoded linker version records, stream ordering, symbol alignment, scope parent/end fields, section contributions, and checksum table layout must match debugger expectations. Type remapping failures cause records to be skipped or debug info to be ignored. Corrupt `.debug$S` records are warned and skipped, but partial global records may remain. Large PDBs can hit MSF page limits, requiring `/pdbpagesize`.

## Test and Build Signals
Tests should cover PDB creation, CodeView type merging, ghash and non-ghash paths, PCH/type-server dependencies, publics, import modules, natvis and named streams, section contributions, source path handling, line table lookup, corrupt debug records, `/summary`, and `/pdbpagesize`. Build signals follow LLVM CodeView/PDB Native API changes.

