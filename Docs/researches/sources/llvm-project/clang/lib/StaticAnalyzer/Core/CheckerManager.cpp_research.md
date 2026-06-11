# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/CheckerManager.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CheckerManager.cpp`
- Purpose: central dispatcher/registry runtime for analyzer callbacks, spanning AST-only and path-sensitive checker hooks.
- Important symbols:
  - `hasPathSensitiveCheckers()`: cheap feature gate over callback vectors.
  - AST callbacks: `runCheckersOnASTDecl`, `runCheckersOnASTBody` with decl-kind caching.
  - Generic dispatcher template: `expandGraphWithCheckers`, which pipelines `ExplodedNodeSet`s through checker callbacks.
  - Per-hook context structs: `CheckStmtContext`, `CheckObjCMessageContext`, `CheckCallContext`, `CheckLocationContext`, `CheckBindContext`, `CheckBlockEntranceContext`, `CheckBeginFunctionContext`, `CheckBranchConditionContext`, `CheckNewAllocatorContext`, `CheckDeadSymbolsContext`.
  - Stateful hooks: `runCheckersForRegionChanges`, `runCheckersForPointerEscape`, `runCheckersForEvalAssume`, `runCheckersForEvalCall`.
  - Registration methods: `_registerForPreStmt`, `_registerForPostCall`, etc.
  - Caching: `getCachedStmtCheckersFor`.
- Dependencies: `Checker`, `CheckerContext`, `ExprEngine`, `ProgramPoint`, `CallEvent`, `SVals`, LLVM time profiler.
- Integration role: this is the execution bus between `ExprEngine/CoreEngine` and concrete checker callbacks; it creates tagged program points, checker contexts, and node builders.
- Risks:
  - `EvalCall` assumes at most one checker evaluates a call; enforced by debug-only assertion, less strict in release.
  - many callback paths clone `CallEvent`/`ObjCMethodCall` with new state per predecessor, so correctness depends on those clone semantics.
  - cached stmt/decl checker lookup keys on class/kind only; per-node dynamic filtering must already be encoded in registration predicates.
- Study notes: understand `expandGraphWithCheckers` first; most hook runners are thin wrappers around it plus the right `ProgramPoint`.
