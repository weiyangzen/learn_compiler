# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/MergedFunctionsInfo.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/MergedFunctionsInfo.h`
Represents multiple `FunctionInfo` payloads grouped under one primary function due to overlapping/merged ranges. Important APIs are `clear`, `isValid`, `getFuncsDataExtractors`, `decode`, and `encode`. Dependencies include `ExtractRanges`, `FunctionInfo`, `GsymReader`, `GsymDataExtractor`, and `FileWriter`; integration role is preserving alternate function records that share an address region. Risks/study notes: raw extractor access suggests consumers may defer full decode for performance, so stream layout stability matters.
