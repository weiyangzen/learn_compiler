# Research: sources/llvm-project/clang/test/Sema/array-declared-as-incorrect-type.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/array-declared-as-incorrect-type.c`
Redeclaration consistency test for arrays. It checks that incomplete declarations can be completed compatibly (`a1`, `a3`) but mismatched element type, rank, or dimension order cause redefinition errors (`a2`, `a4`, `a5`). Integration is with tentative/incomplete array type merging.
