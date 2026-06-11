# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/MemProfContextDisambiguation.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/MemProfContextDisambiguation.h`
- Purpose: pass API for memprof context disambiguation of allocation calls, including ThinLTO import application and associated indirect-call promotion support.
- Important symbols: `MemProfContextDisambiguation`, private `ICallAnalysisData`, methods `processModule`, `applyImport`, `initializeIndirectCallPromotionInfo`, `recordICPInfo`, `performICP`; companion cleanup pass `MemProfRemoveInfo`.
- Dependencies/integration: ties together `ModuleSummaryIndex`, `OptimizationRemarkEmitter`, `InstrProfSymtab`, `ICallPromotionAnalysis`, `CallsiteInfo`, and cloning/value-mapping state.
- Risks/study notes: this pass is cross-cut with profiling and ThinLTO import metadata; the header shows that context disambiguation can trigger cloning plus ICP, so profile metadata maintenance is part of correctness.
