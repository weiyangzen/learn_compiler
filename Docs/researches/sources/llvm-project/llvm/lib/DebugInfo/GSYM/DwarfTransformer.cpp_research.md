# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/DwarfTransformer.cpp

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/DwarfTransformer.cpp`
- Purpose: converts DWARF compile-unit/subprogram data into `FunctionInfo`, line tables, inline trees, and optional call-site collections for GSYM.
- Important symbols: `CUInfo`, `getQualifiedNameIndex`, `hasInlineInfo`, `parseInlineInfo`, `convertFunctionLineTable`, `DwarfTransformer::handleDie`, `parseCallSiteInfoFromDwarf`, `convert`, and `verify`.
- Dependencies: DWARF compile units/line tables/DIE APIs, `GsymCreator`, `FunctionInfo`, `InlineInfo`, `OutputAggregator`, `ThreadPool`, and `DIContext` lookup APIs.
- Integration role: this is the main DWARF-to-GSYM ingestion path; it normalizes per-CU file tables into global GSYM file IDs and emits warnings/errors for malformed but recoverable DWARF.
- Risks: thread mode requires eager DIE extraction because LLVM DWARF parsing is not thread-safe. Split-DWARF handling is subtle, and line-table fallback behavior can mask missing sequence data by falling back to declaration file/line. Several warnings intentionally drop malformed inline/callsite data rather than aborting conversion.
- Study notes: qualified-name generation prefers linkage names, otherwise reconstructs namespace/class context; functions with discontiguous DWARF ranges become multiple GSYM `FunctionInfo` entries.
