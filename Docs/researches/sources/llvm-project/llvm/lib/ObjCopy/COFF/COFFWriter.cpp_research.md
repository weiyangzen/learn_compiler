# Research: sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFWriter.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFWriter.cpp`
- Purpose: serializes the mutable `coff::Object` back into COFF/bigobj/PE bytes.
- Important symbols: `finalizeRelocTargets`, `finalizeSymbolContents`, `finalizeSymIdxContents`, `layoutSections`, `finalizeStringTable`, `finalizeSymbolTable`, `finalize`, `writeHeaders`, `writeSections`, `writeSymbolStringTables`, `patchDebugDirectory`, `write`.
- Dependencies/integration: uses the intermediate object model, `StringTableBuilder`, PE/COFF structs, checksum utilities, and a `WritableMemoryBuffer` scratch image before writing to `raw_ostream`.
- Risks/study notes: layout/finalization order matters: raw symbol indices, relocation targets, COMDAT section defs, `.symidx` contents, headers, sections, and string table all depend on each other. Bigobj is allowed only for non-PE outputs. Debug-directory patching rewrites file offsets from RVAs after layout.
