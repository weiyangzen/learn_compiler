# Research: sources/llvm-project/clang/test/Index/c-index-redecls.c

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/c-index-redecls.c`
Stress file containing many repeated `void socrates(void);` declarations to ensure loading/writing ASTs with deep redeclaration chains does not overflow the thread stack. No semantic complexity beyond redecl volume.
