# Research: sources/llvm-project/clang/unittests/AST/ASTContextParentMapTest.cpp

Source group: `group-006104-c764104b4416`
Grouped report: `Docs/researches/groups/group-006104-c764104b4416_research.md`

## `sources/llvm-project/clang/unittests/AST/ASTContextParentMapTest.cpp`
- Purpose: regression tests for `ASTContext::getParents(...)` across declarations, statements, `TypeLoc`, `NestedNameSpecifierLoc`, template instantiations, traversal-scope filtering, lambda internals, friend type nodes, and tuple-like decomposition support.
- Important symbols: `MatchVerifier<T>` drives matcher-based assertions; direct AST construction uses `tooling::buildASTFromCode`; `Ctx.setTraversalScope(...)` is explicitly validated.
- Dependencies: `clang/AST/ASTContext.h`, AST matchers/finder, tooling, `gtest`, `gmock`.
- Integration role: guards the AST parent-map implementation, especially tricky cases where one node can have multiple logical parents or parent visibility changes under traversal scope.
- Risks: many assertions depend on exact AST ownership/parenting semantics, so internal AST refactors can legitimately break tests; several tests are language-mode sensitive (`Lang_CXX11`, `Lang_CXX20`).
- Study notes: the file is a good map of nontrivial parent-map behavior, especially template-instantiation dual ancestry and the `FriendDecl`/`TypeLoc` ownership distinction.
