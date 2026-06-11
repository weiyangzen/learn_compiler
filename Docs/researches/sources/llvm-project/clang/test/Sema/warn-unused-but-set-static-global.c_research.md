# Research: sources/llvm-project/clang/test/Sema/warn-unused-but-set-static-global.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unused-but-set-static-global.c`
Exercises file-scope `static` / internal-linkage globals that are assigned but never meaningfully used, with an option to disable global warnings. It covers header-defined statics, cross-function reads/writes, volatile behavior, structs, pointers, function pointers, null checks, and address-taken exemptions. This is the C-side dataflow test for “set but not used” on globals.
