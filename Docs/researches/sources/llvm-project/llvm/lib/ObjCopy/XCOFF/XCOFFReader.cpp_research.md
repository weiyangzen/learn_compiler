# Research: sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFReader.cpp

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFReader.cpp`
- Purpose: reads 32-bit XCOFF files into the objcopy `Object`.
- Important symbols: `readSections` copies headers, section contents, and relocation arrays; `readSymbols` copies symbol entries and raw auxiliary bytes; `create()` rejects 64-bit XCOFF, reads headers, reserves vectors, and captures the string table.
- Dependencies/integration: depends on `XCOFFObjectFile` section/symbol iteration helpers and raw data accessors.
- Risks/study notes: 64-bit XCOFF is explicitly unsupported; auxiliary symbols remain opaque blobs, so semantic validation/editability is deferred.
