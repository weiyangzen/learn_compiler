# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymReaderV2.cpp

Source group: `group-006325-28a09a7e7e2a`
Grouped report: `Docs/researches/groups/group-006325-28a09a7e7e2a_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymReaderV2.cpp`
Purpose: version-2 GSYM reader glue plus a human-readable dumper. `parseHeaderAndGlobalDataEntries()` switches header parsing to `HeaderV2` and starts global-data parsing after `HeaderV2::getEncodedSize()`, while `dump()` reconstructs section ordering from raw bytes, prints UUID/address/file/string-table state, and decodes each `FunctionInfo` via inherited `GsymReader` APIs. Dependencies are `MemoryBuffer`, `GsymDataExtractor`, `GlobalData`, `HeaderV2`, and base-reader helpers; integration-wise this is the V2-specific frontend for inspection/debugging. Risks/study notes: the dump path assumes `GlobalData::decode()` cannot fail after coarse bounds checks, dereferences `getAddress(I)` directly, and formats 64-bit address offsets with `HEX32` in the `case 8` branch, which looks like a truncating display bug.
