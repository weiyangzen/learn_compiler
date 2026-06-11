# Research: sources/llvm-project/llvm/include/llvm/Analysis/IVUsers.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/IVUsers.h`
- Purpose: bookkeeping for “interesting” uses of induction-variable-derived expressions within a loop.
- Important symbols: `IVStrideUse`, `IVUsers`, `AddUsersIfInteresting`, `AddUser`, `getReplacementExpr`, `getExpr`, `getStride`, legacy/new PM pass wrappers.
- Dependencies: `Loop`, `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `ScalarEvolutionNormalization`, `CallbackVH`.
- Integration role: tracks reducible IV uses, supports post-inc transformation bookkeeping via `PostIncLoopSet`, and maintains an intrusive list of tracked uses.
- Risks/study notes: `IVStrideUse` is a `CallbackVH`, so use-tracking depends on deletion callbacks. `IVUsers` also records ephemeral assume-only values, which means user discovery is filtered for optimization relevance rather than raw operand use.
