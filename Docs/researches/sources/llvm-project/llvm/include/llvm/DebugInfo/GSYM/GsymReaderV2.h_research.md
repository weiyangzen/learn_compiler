# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/GsymReaderV2.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/GsymReaderV2.h`
Implements the V2 reader specialization. It mirrors V1 structurally but uses `HeaderV2`, V2 offset widths, and V2 section-table parsing. Dependencies are `GsymReader` and `HeaderV2`; integration role is binding the flexible GlobalData layout to common lookup/dump APIs. Study note: this header isolates version-specific metadata while reusing the base class for address lookup and function decoding.
