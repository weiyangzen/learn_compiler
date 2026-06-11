# Research: sources/llvm-project/llvm/include/llvm/Analysis/ScalarEvolution.h

Source group: `group-006161-6a56e32f1155`
Grouped report: `Docs/researches/groups/group-006161-6a56e32f1155_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/ScalarEvolution.h`
- Purpose: declares LLVM’s main scalar-evolution analysis, including the SCEV IR, loop-trip-count reasoning, predicate system, caching, invalidation, and pass wrappers.
- Important symbols/configuration: `SCEVNoWrapFlags` encode `NW/NUW/NSW`; `SCEVUseT` stores a SCEV pointer plus use-site nowrap bits and supports dense-map/casting integration; base classes `SCEV`, `SCEVPredicate`, `SCEVComparePredicate`, `SCEVWrapPredicate`, `SCEVUnionPredicate` define symbolic expressions and assumptions; `ScalarEvolution` exposes a very large API for constructing SCEVs, trip counts, ranges, dominance/loop disposition, guarded reasoning, invalidation, and rewriting; nested types like `ExitLimit`, `BackedgeTakenInfo`, `LoopGuards`, `FoldID`, and `PredicatedScalarEvolution` reveal key internal analysis mechanisms.
- Dependencies: deeply integrated with IR, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `TargetLibraryInfo`, `DataLayout`, constant-range analysis, value handles, pass managers, and SCEV expression classes from `ScalarEvolutionExpressions.h`.
- Integration role: this is foundational analysis infrastructure for loop optimizations, dependence reasoning, induction-variable handling, alias support, and other passes needing symbolic loop evolution or trip counts.
- Risks/study notes: the API surface is huge and heavily cached; many queries depend on precise invalidation (`forgetValue`, `forgetLoop`, `forgetAllLoops`, disposition/range cache clearing). The distinction between exact, constant-max, symbolic-max, and predicated answers is critical, as is the difference between loop-invariant, loop-uniform, and loop-computable expressions.
