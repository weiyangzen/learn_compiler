# Research: sources/llvm-project/clang/test/Sema/prototype-redecls.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/prototype-redecls.c`
Classic C prototype-vs-K&R redeclaration coverage. It distinguishes hard conflicts from cases where default promotions make old-style definitions acceptable, and includes a builtin-redeclaration note check with `rintf`. Study this for function type compatibility rules.
