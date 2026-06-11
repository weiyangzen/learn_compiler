# Research: sources/llvm-project/clang/test/Modules/tag-injection.c

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/tag-injection.c`
- Purpose: C-language test for tag visibility/injection across submodules, especially incomplete vs complete struct visibility.
- Important symbols/configuration: local header synthesis defines `struct a;` in one submodule and `struct b {}; void foo(struct b*);` in another; uses `f(struct a*)`, `g(struct b*)`, and an object definition `struct b b`.
- Dependencies/integration: builds module `X` with submodules `a` and `b` from a generated module map, then includes only `a.h`.
- Risks/study notes: comment notes a known limitation around C compatible-types merging; declaration use in function parameters can make a tag visible enough for lookup without making its definition usable for object definition.
