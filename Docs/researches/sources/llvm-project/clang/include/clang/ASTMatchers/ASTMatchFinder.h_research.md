# Research: sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchFinder.h

Source group: `group-004776-e6b49aed1020`
Grouped report: `Docs/researches/groups/group-004776-e6b49aed1020_research.md`

## `sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchFinder.h`
Purpose: public entry point for Clang AST matcher execution, connecting matcher expressions to callbacks over an AST or subtree.

Important symbols/configuration:
- `MatchFinder` owns matcher registrations grouped by node category in `MatchersByType`.
- `MatchResult` packages `BoundNodes`, `ASTContext`, and `SourceManager`.
- `MatchCallback` defines `run`, TU lifecycle hooks, profiling ID, and optional traversal-kind override.
- `MatchFinderOptions` controls per-check profiling plus header/module skipping.
- Overloads of `addMatcher` support declarations, types, statements, `NestedNameSpecifier`, `TypeLoc`, ctor initializers, template argument locs, and attrs.
- Helper free functions `match`, `matchDynamic`, and `selectFirst` support one-off matching in tools/tests.

Dependencies/integration:
- Depends on `ASTMatchers.h`, LLVM timer/string/small-set utilities, and `std::optional`.
- This is the bridge between matcher DSL construction and actual AST traversal/consumer creation.

Risks:
- `addDynamicMatcher` sacrifices compile-time type safety; invalid top-level matchers can be accepted only at runtime.
- Callback ownership is external; `MatchFinder` does not own `MatchCallback*`.
- Traversal order is part of the documented contract, so internal matcher scheduling changes are semantically relevant.

Study notes:
- Read `MatchersByType` to understand the execution buckets.
- The templated `match(...)` helpers are convenient adapters around a temporary `MatchFinder` plus `CollectMatchesCallback`.
