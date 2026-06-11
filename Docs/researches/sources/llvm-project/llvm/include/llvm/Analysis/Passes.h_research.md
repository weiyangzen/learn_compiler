# Research: sources/llvm-project/llvm/include/llvm/Analysis/Passes.h

Source group: `group-006160-c356e51f86f6`
Grouped report: `Docs/researches/groups/group-006160-c356e51f86f6_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/Passes.h`
- Purpose: legacy factory declarations for a few analysis passes.
- Important symbols: `createLazyValueInfoPass`, `createDependenceAnalysisWrapperPass`, `createRegionInfoPass`.
- Dependencies: only forward declarations of pass base classes plus `LLVM_ABI`.
- Integration role: compatibility surface for old pass-manager construction.
- Risks/study notes: this header is intentionally thin and legacy-oriented; no new-PM counterparts are declared here.
