# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfStringPool.cpp

Source group: `group-006273-988da98cce3d`
Grouped report: `Docs/researches/groups/group-006273-988da98cce3d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfStringPool.cpp`
- Purpose: implements DWARF string interning plus emission of `.debug_str` and optional string-offset tables.
- Important symbols: `getEntryImpl` interns strings, assigns byte offsets, optionally creates per-string temp symbols; `getIndexedEntry` assigns stable strx indices; `emitStringOffsetsTableHeader` writes DWARF v5 contribution header; `emit` sorts by offset and emits strings plus indexed offsets.
- Dependencies/configuration: behavior depends on `AsmPrinter::doesDwarfUseRelocationsAcrossSections()`, DWARF offset byte size, DWARF version, and streamer section switching. Uses `DwarfStringPoolEntry` fields `Offset`, `Index`, and `Symbol`.
- Integration role: supports `DwarfUnit::addString` and `DwarfFile::emitStrings`; indexed emission is the backend support for `DW_FORM_strx*` / GNU split-DWARF string indices.
- Risks/study notes: correctness depends on `NumBytes` and `NumIndexedStrings` monotonicity; `UseRelativeOffsets` changes emission semantics materially; assertions enforce symbol-creation policy consistency between pool config and entries.
