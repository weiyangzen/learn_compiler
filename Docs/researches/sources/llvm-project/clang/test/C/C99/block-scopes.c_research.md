# Research: sources/llvm-project/clang/test/C/C99/block-scopes.c

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/C/C99/block-scopes.c`
Purpose: tests C99 block scoping for declarations in selection/iteration control expressions. Symbols/config: global `enum {a, b}`, inner `enum {b, a}` inside `if (sizeof(...))`, version-gated `_Static_assert`s. Deps/integration: name lookup and scope lifetime rules. Risks/study notes: contrasts C89 leakage with C99 containment; the conditional asserts encode the language-version semantic change directly.
