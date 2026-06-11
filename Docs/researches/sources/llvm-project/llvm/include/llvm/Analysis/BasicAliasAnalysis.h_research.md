# Research: sources/llvm-project/llvm/include/llvm/Analysis/BasicAliasAnalysis.h

Source group: `group-006156-99ca97b5d8b3`
Grouped report: `Docs/researches/groups/group-006156-99ca97b5d8b3_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/BasicAliasAnalysis.h`
Purpose: declares LLVM’s default stateless, local alias analysis implementation. Important symbols are `BasicAAResult` and its query surface (`alias`, `aliasErrno`, `getModRefInfo`, `getModRefInfoMask`, `getArgModRefInfo`, `getMemoryEffects`), plus internal decomposition hooks like `DecomposeGEPExpression`, `constantOffsetHeuristic`, `aliasGEP`, `aliasPHI`, `aliasSelect`, and `aliasCheckRecursive`; the file also exposes new-PM `BasicAA` and legacy `BasicAAWrapperPass`. Dependencies are `AliasAnalysis`, `AssumptionCache`, `DataLayout`, `TargetLibraryInfo`, and optionally `DominatorTree`. Risks/study notes: precision depends on whether the query permits dominator-tree use and whether values may be cross-iteration equal, the implementation is intentionally stateless semantically even though it carries a `Visited` scratch set, and most real algorithm detail lives in the corresponding source file.
