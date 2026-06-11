# Research: sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFReader.h

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFReader.h`
- Purpose: declares the XCOFF reader.
- Important symbols: `XCOFFReader::create()`, private `readSections/readSymbols`, and stored `const XCOFFObjectFile &XCOFFObj`.
- Dependencies/integration: simple adapter from `XCOFFObjectFile` to `objcopy::xcoff::Object`.
- Risks/study notes: API surface reflects the limited feature set; no polymorphic reader hierarchy is used here unlike Mach-O/Wasm.
