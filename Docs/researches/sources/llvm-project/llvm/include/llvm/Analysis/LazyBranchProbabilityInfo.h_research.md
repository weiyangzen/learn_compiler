# Research: sources/llvm-project/llvm/include/llvm/Analysis/LazyBranchProbabilityInfo.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/LazyBranchProbabilityInfo.h`
- Purpose: legacy-PM wrapper for on-demand `BranchProbabilityInfo`.
- Important symbols: `LazyBranchProbabilityInfoPass`, nested `LazyBranchProbabilityInfo`, `getBPI`, `getLazyBPIAnalysisUsage`, `initializeLazyBPIPassPass`, and `BPIPassTrait`.
- Dependencies: `BranchProbabilityInfo`, `LoopInfo`, `TargetLibraryInfo`, legacy `FunctionPass`.
- Integration role: companion to lazy BFI; `BPIPassTrait` allows generic code to work with either eager BPI or lazy wrapper types.
- Risks: same invalidation caveat as lazy BFI; the nested lazy object requires valid `Function`, `LoopInfo`, and optionally `TLI` at calculation time.
- Study notes: specialization of `BPIPassTrait<LazyBranchProbabilityInfoPass>` is what makes the lazy/eager abstraction usable by templated consumers.
