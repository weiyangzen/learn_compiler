# Research: sources/llvm-project/llvm/lib/Analysis/ModuleSummaryAnalysis.cpp

Source group: `group-006258-7b5e93ced722`
Grouped report: `Docs/researches/groups/group-006258-7b5e93ced722_research.md`

## `sources/llvm-project/llvm/lib/Analysis/ModuleSummaryAnalysis.cpp`
- Builds `ModuleSummaryIndex`, the summary graph consumed by ThinLTO/LTO for importing, promotion, devirtualization, memprof, and related whole-program decisions.
- The central pipeline is `buildModuleSummaryIndex()` calling `computeFunctionSummary()`, `computeVariableSummary()`, and `computeAliasSummary()`, then performing final import-eligibility filtering and optional DOT export.
- Important configuration/knobs include `ForceSummaryEdgesCold`, `ModuleSummaryDotFile`, `EnableMemProfIndirectCallSupport`, `MaxSummaryIndirectEdges`, `ScalePartialSampleProfileWorkingSetSize`, `MaxNumVTableAnnotations`, and `MemProfReportHintedSizes`.
- Function summarization collects instruction counts, call edges with hotness, ref/load/store-only edges, type-test and type-checked-load devirt metadata, memprof callsites/alloc contexts, stack-safety parameter access summaries, and import blockers such as inline asm, blockaddress, and local-linkage ifunc references.
- Variable and vtable summarization adds global ref edges, import restrictions, type metadata compatibility mappings, and `VTableFuncList` extraction from constant initializers; alias summaries connect alias GUIDs back to a single aliasee summary.
- Risks/study notes: this file is dense with ThinLTO policy assumptions; many paths are guarded by linkage/importability rules; memprof handling must stay in sync with backend logic (`mayHaveMemprofSummary()`); read `findRefEdges()` first, then `computeFunctionSummary()`, then the final filtering loop in `buildModuleSummaryIndex()`.
