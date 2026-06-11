# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/GlobalData.cpp

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GlobalData.cpp`
- Purpose: serializes and parses V2+ global section directory entries.
- Important symbols: `GlobalData::{encode,decode}` and `getNameForGlobalInfoType`.
- Dependencies: `FileWriter`, `GsymDataExtractor`, and `GlobalInfoType`.
- Integration role: this is the metadata directory for the V2 container layout, describing offsets/sizes of major sections.
- Risks: `decode` only checks for 20 available bytes and trusts the enum value; semantic validation happens later in `GsymReader`.
- Study notes: current known section types include address tables, string/file tables, function info, UUID, and terminator.
