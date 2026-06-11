# Research: sources/llvm-project/clang/test/OpenMP/groupprivate_ast_print.cpp

Source group: `group-005873-fee7c089cb14`
Grouped report: `Docs/researches/groups/group-005873-fee7c089cb14_research.md`

## `sources/llvm-project/clang/test/OpenMP/groupprivate_ast_print.cpp`
Purpose: AST coverage for OpenMP 6.0 `#pragma omp groupprivate`.

Important symbols/configuration: tests globals, static data member `St1::b`, static local in template `foo<T>()`, and static local in `main`. FileCheck looks for `OMPGroupPrivateDeclAttr` on declarations and matching `OMPGroupPrivateDecl` nodes with `DeclRefExpr` targets.

Dependencies/integration role: validates parsing and AST attachment for the new `groupprivate` directive in both full OpenMP and simd-only modes, on Darwin and Linux triples.

Risks/study notes: no semantic stress here; it is focused on declaration attachment and AST node emission. It shows `groupprivate` is modeled as declaration-affecting metadata rather than a statement-like region.
