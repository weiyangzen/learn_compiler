# Research: sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFObject.h

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFObject.h`
- Purpose: defines the in-memory XCOFF objcopy model.
- Important symbols: `Section` stores raw `XCOFFSectionHeader32`, contents, and `XCOFFRelocation32` vector; `Symbol` stores raw `XCOFFSymbolEntry32` plus opaque auxiliary-entry bytes; `Object` aggregates file header, optional header, sections, symbols, and string table.
- Dependencies/integration: mirrors `XCOFFObjectFile` data closely, enabling largely opaque read/write behavior.
- Risks/study notes: model is 32-bit-centric and intentionally unparsed at fine granularity, which simplifies round-trip preservation but limits semantic edits.
