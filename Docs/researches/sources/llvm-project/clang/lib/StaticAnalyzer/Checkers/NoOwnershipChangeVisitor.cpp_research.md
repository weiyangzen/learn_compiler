# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NoOwnershipChangeVisitor.cpp

Source group: `group-004994-1ef8691d7040`
Grouped report: `Docs/researches/groups/group-004994-1ef8691d7040_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NoOwnershipChangeVisitor.cpp`
- Purpose: implementation of a reusable bug-report visitor that explains paths where ownership of a resource did not change across a call.
- Important symbols: `OwnershipBindingsHandler` walks store bindings to collect “owners” of a tracked symbol; `getOwnersAtNode()`, `getFunctionName()`, `wasModifiedInFunction()`, and `maybeEmitNoteForParameters()` provide the core logic.
- Dependencies/integration: built on `StoreManager::BindingsHandler`, `NoStateChangeFuncVisitor`, `CallEvent`, and exploded-graph state comparison. It is used by `MallocChecker`’s `NoMemOwnershipChangeVisitor`.
- Risks/study notes: ownership inference is heuristic. `wasModifiedInFunction()` only checks resource-state changes and whether owner sets shrink in a subset-safe way; dead-store pruning can affect observable owners.
