# Research: sources/llvm-project/llvm/lib/DebugInfo/LogicalView/Readers/LVCodeViewReader.cpp

Source group: `group-006326-929edc26262f`
Grouped report: `Docs/researches/groups/group-006326-929edc26262f_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/LogicalView/Readers/LVCodeViewReader.cpp`
- Purpose: CodeView/PDB reader implementation. It loads type streams, symbol streams, line tables, inlinee data, and target/disassembly context, then builds logical scopes and lines from COFF object files or PDBs.
- Important symbols/configuration:
  - `getSymbolKindName()` and `formatRegisterId()` are formatting helpers used in diagnostics and register naming.
  - Relocation helpers (`cacheRelocations`, `resolveSymbol`, `resolveSymbolName`, `printRelocatedField`, `getLinkageName`) recover symbol names from COFF relocation sites, which is critical for line-table and scope association.
  - `isSystemEntry()` heuristically marks compiler/runtime-generated entities as system/internal based on name patterns.
  - `initializeFileAndStringTables()` preloads CodeView file checksum and string tables from `.debug$S` subsections.
  - `loadTypeServer()` supports `/Zi` objects by loading external PDB type servers and validating GUIDs.
  - `loadPrecompiledObject()` supports `/Yc`/`/Yu` precompiled-header object files by reconstructing a combined type stream from `.debug$P`.
  - `traverseTypeSection()` chooses among inline types, type-server PDB, or precompiled-object type sources.
  - `traverseSymbolSection()` parses `.debug$S` subsections, defers line-table processing until all prerequisite subsections are seen, then creates lines/instructions and merges them per function.
  - `createScopes(COFFObjectFile&)` and `createScopes(PDBFile&)` are the two main ingestion pipelines.
  - `processModule()` finalizes one PDB module’s accumulated lines/ranges/public names/instructions.
- Dependencies:
  - LLVM CodeView parsing (`CVTypeVisitor`, `CVSymbolVisitor`, `DebugLinesSubsectionRef`, `DebugInlineeLinesSubsectionRef`).
  - PDB Native streams (`TpiStream`, `DbiStream`, `GlobalsStream`, `SymbolStream`, `NativeSession`).
  - `LVBinaryReader` facilities for target loading, address mapping, instruction creation, and line processing.
  - `LVLogicalVisitor`, `LVTypeVisitor`, `LVSymbolVisitor` for semantic translation.
- Integration role: this file is the format-specific coordinator for Microsoft debug info. It bridges raw CodeView/PDB records into the generic LogicalView object graph and hands off address-aware work to `LVBinaryReader`.
- Risks:
  - Much of the object-file path depends on relocation-based symbol resolution; malformed or nonstandard relocations can break linkage-name association.
  - Type-server and precompiled-header support depend on external files being present and matching signatures/GUIDs.
  - `isSystemEntry()` is heuristic string matching, so false positives/negatives can alter visibility.
  - Line processing is deferred and stateful (`CULines`, module switching, inlinee accumulation); ordering bugs would be hard to diagnose.
- Study notes:
  - Separate the three layers mentally:
    1. raw subsection/type/symbol traversal,
    2. semantic object creation via visitors,
    3. address/line/instruction post-processing.
  - The COFF path is relocation-heavy; the PDB path is module-stream-heavy.
