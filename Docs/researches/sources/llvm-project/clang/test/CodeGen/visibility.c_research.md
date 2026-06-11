# Research: sources/llvm-project/clang/test/CodeGen/visibility.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/visibility.c`
Purpose: checks default/protected/hidden visibility propagation to globals, functions, `__private_extern__`, pragma-applied visibility, and implicit function declarations. Symbols `g_*`, `f_*`, `test1`-`test5`, `func`, `call`, and `call2` cover the surface; risk is implicit or redeclared entities inheriting the wrong visibility.
