# Research: sources/llvm-project/llvm/lib/Object/XCOFFObjectFile.cpp

Source group: `group-006370-882be1c56dbb`
Grouped report: `Docs/researches/groups/group-006370-882be1c56dbb_research.md`

## `sources/llvm-project/llvm/lib/Object/XCOFFObjectFile.cpp`
- Purpose: core XCOFF reader for LLVM `ObjectFile`, covering 32/64-bit headers, sections, symbols, relocations, loader/import tables, exception entries, and traceback-table parsing.
- Important symbols/config: `getObject`/`Binary::checkOffset` enforce bounded reads; `XCOFFObjectFile::create` builds the in-memory view; `getSymbolType`, `getSymbolFlags`, `getNumberOfRelocationEntries`, `relocations`, `parseStringTable`, `getImportFileTable`, `XCOFFSymbolRef::isFunction`, and `getXCOFFCsectAuxRef` encode most XCOFF-specific semantics.
- Dependencies/integration: depends on `llvm/Object/XCOFFObjectFile.h`, `Binary`, `DataExtractor`, `SubtargetFeatures`, and XCOFF constants/record layouts; integrates through `ObjectFile::createXCOFFObjectFile` and iterator APIs consumed by generic LLVM object tooling.
- Risks/study notes: many malformed-input paths are softened with `consumeError` instead of propagating failure; debug-only pointer validation uses `report_fatal_error`; symbol/function classification is heuristic-heavy for csects and auxiliary entries; `tryGetCPUName()` is stubbed as `"future"` and `getFeatures()` returns empty, so target metadata is intentionally incomplete.
