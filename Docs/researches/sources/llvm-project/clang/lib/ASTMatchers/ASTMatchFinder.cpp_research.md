# Research: sources/llvm-project/clang/lib/ASTMatchers/ASTMatchFinder.cpp

Source group: `group-004842-ecbc9dbf6cb4`
Grouped report: `Docs/researches/groups/group-004842-ecbc9dbf6cb4_research.md`

## `sources/llvm-project/clang/lib/ASTMatchers/ASTMatchFinder.cpp`
- Purpose: core execution engine for Clang AST matchers. It drives `RecursiveASTVisitor` traversal, runs registered matchers, supports child/descendant/ancestor queries, and dispatches `MatchCallback`s with bound nodes.
- Important symbols:
  - `MatchChildASTVisitor`: subtree visitor used by `has`, `hasDescendant`, and related recursive matchers, with depth control and optional early exit depending on `BindKind`.
  - `MatchASTVisitor`: top-level visitor implementing `ASTMatchFinder`; owns matcher dispatch, memoization cache, traversal-state flags, typedef/ObjC alias tables, and callback timing.
  - `MatchKey` / `MemoizedMatchResult`: cache key/value for recursive matcher memoization. Key includes matcher id, node, bound nodes, traversal kind, and match type.
  - `CurMatchData` / `TraceReporter`: crash/debug support for “currently matching” state, including bound-node dumps.
- Dependencies/configuration:
  - Depends on Clang AST traversal/runtime types (`ASTContext`, `RecursiveASTVisitor`, `DynTypedNode`, `TraversalKind`) and LLVM containers/timing (`DenseMap`, `StringMap`, `TimeRecord`).
  - Memoization is capped by `MaxMemoizationEntries = 10000`; cache is cleared wholesale when exceeded.
  - Profiling is gated by `MatchFinderOptions::CheckProfiling`.
- Integration role:
  - `MatchFinder::addMatcher*` populates matcher tables; `matchAST()` constructs `MatchASTVisitor`, traverses the TU, and calls `onStartOfTranslationUnit` / `onEndOfTranslationUnit`.
  - Recursive queries (`matchesChildOf`, `matchesDescendantOf`, `matchesAncestorOf`) are implemented here, not in individual matcher definitions.
  - Handles special traversal cases for lambdas, rewritten operators, range-for, ctor initializers, template instantiations, and “ignore unless spelled in source” behavior.
- Risks:
  - Cache keys depend on `BoundNodesTreeBuilder::isComparable()` and node memoization identity; non-identity nodes fall back to uncached matching.
  - Cache eviction is coarse: once size exceeds threshold, everything is dropped.
  - Traversal semantics are subtle; multiple flags (`TraversingASTNodeNotSpelledInSource`, `...NotAsIs`, `...ChildrenNotSpelledInSource`) affect whether a matcher is even allowed to run.
  - `typeHasMatchingAlias` and base-class matching intentionally use primary templates in some dependent cases; comment notes this is not fully correct.
- Study notes:
  - Read `matchWithFilter()` and `getFilterForKind()` first to understand fast-path dispatch.
  - Then trace `DynTypedMatcher::matches()` from `ASTMatchersInternal.cpp` to see how traversal-kind scopes and ignored-node rewriting interact with this visitor.
  - Ancestor matching is breadth-first after the unique-parent chain; that order matters for which nodes end up bound.
