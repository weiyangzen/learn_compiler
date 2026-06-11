# Research: sources/llvm-project/llvm/lib/Analysis/LazyBranchProbabilityInfo.cpp

Source group: `group-006255-844e6d873805`
Grouped report: `Docs/researches/groups/group-006255-844e6d873805_research.md`

## `sources/llvm-project/llvm/lib/Analysis/LazyBranchProbabilityInfo.cpp`
- Purpose: Legacy-pass-manager wrapper for lazily computing branch probabilities on demand.
- Important symbols/configuration: `LazyBranchProbabilityInfoPass` stores `std::unique_ptr<LazyBranchProbabilityInfo>` as `LBPI`; `runOnFunction()` constructs it from `Function`, `LoopInfo`, and `TargetLibraryInfo`; `releaseMemory()` resets the pointer.
- Dependencies: `LoopInfoWrapperPass`, `TargetLibraryInfoWrapperPass`, `DominatorTreeWrapperPass`, pass initialization macros.
- Integration role: Foundation for lazy BFI and other legacy consumers that want BPI without eager analysis cost.
- Risks: Like lazy BFI, actual analysis is deferred, so runtime cost shifts to query sites. DT is required indirectly to keep loop-info update assumptions valid.
- Study notes: `getLazyBPIAnalysisUsage()` centralizes dependency wiring for downstream passes.
