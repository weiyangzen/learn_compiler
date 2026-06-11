# Research: sources/llvm-project/clang/include/clang/Sema/CleanupInfo.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/CleanupInfo.h`
- Purpose: tiny state object for whether an expression requires `ExprWithCleanups` and whether those cleanups have side effects.
- Important symbols: `exprNeedsCleanups`, `cleanupsHaveSideEffects`, `setExprNeedsCleanups`, `reset`, `mergeFrom`.
- Dependencies/integration/risk: purely local value object; `mergeFrom`’s OR semantics make it suitable for accumulating subexpression cleanup state.
