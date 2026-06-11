# Research: sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFObject.h

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFObject.h`
- Purpose: defines the in-memory COFF object schema used by objcopy.
- Important symbols: `Relocation`, `Section`, `AuxSymbol`, `Symbol`, `Object`, plus helpers `copySymbol` and `copyPeHeader`.
- Dependencies/integration: bridges LLVM object-file structs (`coff_section`, `coff_symbol32`, PE headers) with mutation-friendly containers and unique IDs.
- Risks/study notes: `StringRef` fields often alias source buffers unless `OwnedContents` is set. `UniqueId`/`TargetSectionId`/`WeakTargetSymbolId` are central to mutation safety before final raw indices are assigned.
