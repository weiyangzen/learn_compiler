# Research: sources/llvm-project/llvm/include/llvm/IR/Analysis.h

Source group: `group-006197-d14106ea24d3`
Grouped report: `Docs/researches/groups/group-006197-d14106ea24d3_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Analysis.h`
- Purpose: core pass-manager types for identifying analyses and tracking preservation/invalidations.
- Important symbols: `AnalysisKey`, `AnalysisSetKey`, `AllAnalysesOn<IRUnitT>`, `CFGAnalyses`, `PreservedAnalyses`, and nested `PreservedAnalysisChecker`.
- Dependencies: `SmallPtrSet`, LLVM ABI/export annotations, forward-declared `Function` and `Module`.
- Integration role: transformation passes return `PreservedAnalyses` to describe what remains valid; analyses query preservation through checker objects and set IDs instead of RTTI.
- Risks: behavior around `abandon()` is stricter than simple non-preservation and overrides set-based preservation; Windows requires explicit template instantiation for `AllAnalysesOn`; misuse of “all preserved” versus explicit abandon can cause stale-analysis bugs.
- Study notes: `PreservedIDs` stores both concrete analysis IDs and set IDs; `NotPreservedAnalysisIDs` wins over preserved sets. `CFGAnalyses` is the standard marker for control-flow-only preservation.
