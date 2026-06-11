# Research: sources/llvm-project/clang/test/CodeGen/arm-inline-asm.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-inline-asm.c`
Purpose: checks ARM inline-asm constraint lowering for `"=Q"`. The single `asm("str %1, %0" : "=Q"(f) : "r"(g));` should become LLVM asm with constraint string `"=*Q,r"`. Risk is constraint translation regressions that would miscompile inline asm despite valid C syntax.
