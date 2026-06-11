# Research: sources/llvm-project/clang/test/Sema/attr-nonnull.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-nonnull.c`
Purpose: narrow test for `nonnull` argument indexing and the “no pointer arguments” warning path. `f1` stresses a long parameter index list, while `f2` checks empty `nonnull()` on a pointerless function; study note: this is mainly parser/semantic bounds coverage, not call-site checking.
