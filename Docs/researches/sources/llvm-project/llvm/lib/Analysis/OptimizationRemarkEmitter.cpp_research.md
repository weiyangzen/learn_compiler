# Research: sources/llvm-project/llvm/lib/Analysis/OptimizationRemarkEmitter.cpp

Source group: `group-006259-c119277c971c`
Grouped report: `Docs/researches/groups/group-006259-c119277c971c_research.md`

## `sources/llvm-project/llvm/lib/Analysis/OptimizationRemarkEmitter.cpp`
- Purpose: analysis/pass wrapper for emitting optimization remarks, optionally annotated with block hotness.
- Important symbols/config: `OptimizationRemarkEmitter` constructors, `invalidate`, `computeHotness`, `emit`; legacy wrapper `OptimizationRemarkEmitterWrapperPass`; new-PM `OptimizationRemarkEmitterAnalysis`.
- Dependencies: `BranchProbabilityInfo`, `LazyBlockFrequencyInfo`, `LoopInfo`, `ProfileSummaryInfo`, `DominatorTree`, `LLVMContext`, pass-registration macros.
- Integration role: gives optimization passes a uniform way to emit diagnostics while depending on BFI only when the context requests hotness. Legacy PM pulls `LazyBlockFrequencyInfoPass` and `ProfileSummaryInfoWrapperPass`; new PM uses `BlockFrequencyAnalysis` and `ModuleAnalysisManagerFunctionProxy`.
- Risks/study notes: the single-arg constructor recomputes DT/LI/BPI/BFI locally, which is useful for ad hoc use but duplicates analysis cost. `invalidate` resets owned BFI first; afterward the `BFI` invalidation check is effectively unreachable when only `OwnedBFI` supplied the pointer.
