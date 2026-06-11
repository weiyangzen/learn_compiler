# Research: sources/llvm-project/llvm/include/llvm/Analysis/IndirectCallPromotionAnalysis.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/IndirectCallPromotionAnalysis.h`
- Purpose: profitability analysis for promoting profiled indirect calls to guarded direct calls.
- Important symbols: `ICallPromotionAnalysis`, `isPromotionProfitable`, `getProfitablePromotionCandidates`, `getPromotionCandidatesForInstruction`.
- Dependencies: `InstrProfValueData` and profile metadata from `InstrProf.h`.
- Integration role: reads value-profile annotations from an indirect call, sorts/selects profitable targets, and returns an owned mutable slice of candidate profile data.
- Risks/study notes: the returned candidate array is backed by internal storage and overwritten on the next query. The policy is profile-driven only; no CFG or target hooks are visible in this header.
