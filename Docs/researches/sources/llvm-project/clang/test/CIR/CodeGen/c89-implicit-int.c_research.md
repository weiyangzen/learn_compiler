# Research: sources/llvm-project/clang/test/CIR/CodeGen/c89-implicit-int.c

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/c89-implicit-int.c`
- Purpose: verifies C89 implicit `int` handling for undeclared type specifiers on globals and functions.
- Important symbols/config: global `test = 0;` and `func(void)` returning `0`; `-std=c89`.
- Dependencies/integration: checks CIR defaults to `!s32i` and LLVM to `i32`.
- Risks/study notes: tiny but useful compatibility test; it guards parsing/type lowering rather than complex codegen.
