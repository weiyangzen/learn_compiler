# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/DwarfTransformer.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/DwarfTransformer.h`
Defines the DWARF-to-GSYM transformation driver. Key API is `convert`, `verify`, and private helpers `parse`, `handleDie`, and `parseCallSiteInfoFromDwarf`; constructor switches control DWARF call-site loading and Mach-O-specific handling. It depends on `DWARFContext`, `ExtractRanges`, `Error`, and `OutputAggregator`, and integrates by filling a `GsymCreator` from DWARF DIEs, line tables, inline info, and optional call-site info. Risks/study notes: threading enters at `convert(uint32_t NumThreads, ...)`, while DIE walking and Apple split-DWARF edge cases are explicitly called out as correctness-sensitive.
