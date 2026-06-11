# Research: sources/llvm-project/clang/test/Sema/warn-overlap.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-overlap.c`
Tests `-Wtautological-overlap-compare` across integer, enum, char, float, and double comparisons. It distinguishes always-true overlap (`x > 2 || x < 3`) from always-false non-overlap (`x > 2 && x < 1`), and verifies suppression for mismatched compared entities or types. Integration role is expression-range reasoning; edge notes include unsigned cases delegated to other tautological warnings and `+0.0` / `-0.0` exceptions.
