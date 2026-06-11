# Research: sources/llvm-project/llvm/include/llvm/Analysis/StackSafetyAnalysis.h

Source group: `group-006162-c716e6ce1ac7`
Grouped report: `Docs/researches/groups/group-006162-c716e6ce1ac7_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/StackSafetyAnalysis.h`
Purpose: public interface for intra- and interprocedural stack safety analysis over allocas and pointer arguments. Important symbols: per-function `StackSafetyInfo` with lazy `InfoTy`, `getInfo`, `print`, and `getParamAccesses`; module-level `StackSafetyGlobalInfo` with `isSafe` and `stackAccessIsSafe`; both new-PM and legacy wrapper passes plus summary helpers `needsParamAccessSummary` and `generateParamAccessSummary`. Dependencies include `ModuleSummaryIndex`, `ScalarEvolution`, `FunctionPass`/`ModulePass`, and function/module analysis managers, indicating integration with ThinLTO summaries and pass pipelines. Risks/study notes: the real algorithm is opaque behind `InfoTy`, but the interface makes clear that missing summary data is treated conservatively and that lifetime/in-bounds proof is central to “safe” classification.
