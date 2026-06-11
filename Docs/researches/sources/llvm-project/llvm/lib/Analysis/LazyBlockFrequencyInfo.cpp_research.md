# Research: sources/llvm-project/llvm/lib/Analysis/LazyBlockFrequencyInfo.cpp

Source group: `group-006255-844e6d873805`
Grouped report: `Docs/researches/groups/group-006255-844e6d873805_research.md`

## `sources/llvm-project/llvm/lib/Analysis/LazyBlockFrequencyInfo.cpp`
- Purpose: Legacy-pass-manager wrapper that defers block frequency computation until clients actually query it.
- Important symbols/configuration: `LazyBlockFrequencyInfoPass` is a `FunctionPass`; `runOnFunction()` seeds `LBFI` with `Function`, `LazyBranchProbabilityInfoPass`, and `LoopInfo`; `print()` prints only `LBFI.getCalculated()`.
- Dependencies: `LazyBranchProbabilityInfoPass`, `LoopInfoWrapperPass`, `DominatorTreeWrapperPass`, LLVM pass-registration macros.
- Integration role: Analysis adapter for consumers wanting BFI semantics without paying upfront computation cost.
- Risks: Requires DT transitively only to satisfy LI update assertions; that dependency is subtle but mandatory. `runOnFunction()` itself does not compute frequencies, so debugging can be confusing unless a client forces evaluation.
- Study notes: `getLazyBFIAnalysisUsage()` is the reusable helper for other legacy passes that want lazy BFI plus its transitive prerequisites.
