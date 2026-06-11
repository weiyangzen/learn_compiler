# Research: sources/llvm-project/clang/test/Sema/warn-enum-compare-typo.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-enum-compare-typo.c`
- Purpose: warns when `<` or `>` in enum initializers likely meant `<<` or `>>`.
- Important symbols: enums grouped by contextual signal: existing shifts, bitwise-or/and flag patterns, and explicit non-warning cases.
- Dependencies/integration: `-Wenum-compare-typo` with parseable fix-its; pragma push/pop confirms group suppression.
- Risks/study notes: the heuristic is context-sensitive, not purely syntactic; presence of bitwise flag patterns is enough to reinterpret a comparison as a likely typo.
