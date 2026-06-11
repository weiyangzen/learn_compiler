# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/FormatUtil.cpp

Source group: `group-006327-ba2e6b2505b3`
Grouped report: `Docs/researches/groups/group-006327-ba2e6b2505b3_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/FormatUtil.cpp`
Purpose: shared string-formatting helpers for PDB/native pretty-printing. Important symbols: `typesetItemList`, `typesetStringList`, `formatChunkKind`, `formatSymbolKind`, `formatTypeLeafKind`, `formatSegmentOffset`, `formatSectionCharacteristics`. Dependencies/integration: relies on CodeView enums, COFF section flags, and formatting adapters/macros like `RETURN_CASE`/`PUSH_FLAG`. Study note: friendly-vs-raw formatting paths are embedded here, so output-stability tests likely depend on these exact strings.
