# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymReaderV1.cpp

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymReaderV1.cpp`
- Purpose: version-1 reader specialization that reconstructs logical section metadata from the fixed v1 layout and provides a human-readable dump.
- Important symbols: `parseHeaderAndGlobalDataEntries` and `dump`.
- Dependencies: `Header`, `GsymDataExtractor`, `FileEntry`, formatting helpers, and base `GsymReader`.
- Integration role: adapts legacy v1 files into the common `GlobalDataSections` abstraction used by the base reader.
- Risks: file-table size is inferred by reading `NumFiles` from the computed offset, so any earlier layout corruption cascades. Function-info section is treated as “rest of file”.
- Study notes: the dump routine is useful for understanding v1 structure: address table, address-info offsets, files, string table, then decoded `FunctionInfo` records.
