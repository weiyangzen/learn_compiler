# Research: sources/llvm-project/clang/test/CodeGen/ubsan-function-attributed.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-function-attributed.c`
Purpose: checks that `-fsanitize=function` hashes encode ABI-relevant function attributes and prototype shape. Symbols `f`, `g`, `f_no_prototype`, and `g_no_prototype` compare emitted hash constants; the risk is unstable or incomplete hash construction.
