# Research: sources/llvm-project/llvm/include/llvm/Transforms/InstCombine/InstCombiner.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/InstCombine/InstCombiner.h`
- Purpose: core instcombine implementation interface used by generic combines and target-specific intrinsic combines.
- Important symbols: class `InstCombiner`, public helpers like `peekThroughBitcast`, `getComplexity`, `isCanonicalPredicate`, `AddOne`, `SubOne`, inversion helpers, worklist-aware mutation helpers, demanded-bits/vector interfaces, and many analysis accessors.
- Dependencies/integration: built around `InstructionWorklist`, `IRBuilder` with callback inserter, `AAResults`, `AssumptionCache`, `TargetLibraryInfo`, `DominatorTree`, `SimplifyQuery`, profile analyses, RPOT, and some target info only for intrinsics.
- Risks/study notes: this header is the contract for safe, worklist-aware IR mutation. The critical study points are the RAUW/erase helpers, inversion legality helpers, and the separation between target-independent canonicalization and limited target-specific intrinsic folding.
