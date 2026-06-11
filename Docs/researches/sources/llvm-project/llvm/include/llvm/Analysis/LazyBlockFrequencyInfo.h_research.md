# Research: sources/llvm-project/llvm/include/llvm/Analysis/LazyBlockFrequencyInfo.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/LazyBlockFrequencyInfo.h`
- Purpose: legacy-PM wrapper for on-demand `BlockFrequencyInfo` computation.
- Important symbols: template `LazyBlockFrequencyInfo<...>` with `setAnalysis`, `getCalculated`, `releaseMemory`; concrete `LazyBlockFrequencyInfoPass`.
- Dependencies: `BlockFrequencyInfo`, `LazyBranchProbabilityInfoPass`, `LoopInfo`, legacy `FunctionPass`.
- Integration role: lets passes declare BFI dependency without paying compute cost unless they actually ask for it.
- Risks: clients must request `getBFI()` before invalidating dependent analyses like loop info/BPI; otherwise cached inputs become stale. Only needed for legacy PM; new PM already computes analyses on demand.
- Study notes: templated core is reusable, but the main consumer here is the legacy pass wrapper.
