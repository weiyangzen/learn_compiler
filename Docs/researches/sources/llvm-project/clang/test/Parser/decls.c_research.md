# Research: sources/llvm-project/clang/test/Parser/decls.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/decls.c`
- Purpose: validates where declarations are legal in C statements and how scope/lookup behave after declaration parsing.
- Key details: checks global, block, and GNU statement-expression declarations; rejects declarations directly as `if`/`for` substatements; accepts label-followed declaration as a C23 extension. Final lookups confirm which names escape scopes (`a`, `v`, `z`, `y`) and which do not (`b`, `w`, `x`, `c`).
- Integration/risk/study notes: good reference for statement-vs-declaration parser boundaries and extension diagnostics.
