# Research: sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFWriter.cpp

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFWriter.cpp`
- Purpose: writes the XCOFF objcopy model back to bytes.
- Important symbols: `finalizeHeaders/finalizeSections/finalizeSymbolStringTable` compute total file size from existing offsets/counts; `writeHeaders`, `writeSections`, and `writeSymbolStringTable` memcpy raw structures into a new buffer.
- Dependencies/integration: assumes `Obj` already contains coherent file offsets and counts; uses `WritableMemoryBuffer` and `raw_ostream`.
- Risks/study notes: almost no recomputation of structural metadata occurs; if header offsets/counts are stale, output will be malformed. Endianness conversion is absent because XCOFF data is written as stored.
