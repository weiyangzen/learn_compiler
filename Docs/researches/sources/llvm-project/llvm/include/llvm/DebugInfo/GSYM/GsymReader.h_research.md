# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/GsymReader.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/GsymReader.h`
Declares the main read/lookup engine for GSYM files. Core responsibilities are file/buffer creation, header/global-section parsing, address-table search, string/file table access, `getFunctionInfo`, fast `lookup`, merged-function expansion, and human-readable dumps; important internals include endianness-aware `AddrOffsets`, `AddrInfoOffsetsData`, `FileEntryData`, `StrTab`, and `GlobalDataSections`. Dependencies span `FunctionInfo`, `GlobalData`, `Header`, `LineEntry`, `StringTable`, `MemoryBuffer`, and endianness/error utilities. Risks/study notes: lookup correctness depends on binary search behavior for overlapping functions and same-start-address entries, and V1/V2 differences are abstracted behind virtual header accessors and `parseHeaderAndGlobalDataEntries`.
