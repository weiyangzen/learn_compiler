# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/HeaderV2.cpp

Source group: `group-006325-28a09a7e7e2a`
Grouped report: `Docs/researches/groups/group-006325-28a09a7e7e2a_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/HeaderV2.cpp`
Purpose: implement the smaller V2 header format and its validation rules. Key pieces are `HeaderV2::checkForError()`, `decode()`, `encode()`, and `operator<<`; V2 replaces explicit string-table offsets/sizes with `StrTableEncoding` and relies on later global-data sections for layout. Dependencies mirror v1 (`GsymDataExtractor`, `FileWriter`, raw streams), and this file defines the binary contract that `GsymReaderV2` expects. Risks/study notes: V2 accepts any `AddrOffSize` from 1 to 8 rather than the v1 power-of-two set, so compatibility depends on the wider format definition, not on reuse of older assumptions.
