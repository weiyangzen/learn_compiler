# Research: sources/llvm-project/llvm/lib/Analysis/PostDominators.cpp

Source group: `group-006259-c119277c971c`
Grouped report: `Docs/researches/groups/group-006259-c119277c971c_research.md`

## `sources/llvm-project/llvm/lib/Analysis/PostDominators.cpp`
- Purpose: constructs and exposes post-dominator trees in both legacy and new pass managers.
- Important symbols/config: `PostDominatorTreeWrapperPass`, `PostDominatorTreeAnalysis`, `createPostDomTree`, printer pass, `ExpensiveChecksEnabled`.
- Dependencies: `PostDominators.h`, IR/pass-manager headers, pass initialization, `VerifyDomInfo` global behavior.
- Integration role: recalculates `PostDominatorTree` per function and offers verification/printing. The custom `dominates(const Instruction *, const Instruction *)` handles cross-block queries via basic-block post-dominance and same-block ordering with PHI special-casing.
- Risks/study notes: same-block semantics are intentionally different from ordinary instruction order; two PHIs are treated as unordered. Invalidation preserves results when function CFG analyses are preserved, reflecting CFG-centric dependency.
