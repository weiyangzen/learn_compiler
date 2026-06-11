# Research: sources/llvm-project/clang/test/CodeGen/tentative-decls.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/tentative-decls.c`
Purpose: validates C tentative-definition lowering for incomplete arrays, incomplete structs, and `static` tentatives. Symbols `r`, `a`, `x`, `y`, `b`, `c`, `c5`, `f0`, `f1`, `func`, and `callfunc` show size resolution, linkage, and “latest tentative wins”; risk is wrong final size or linkage for late-completed declarations.
