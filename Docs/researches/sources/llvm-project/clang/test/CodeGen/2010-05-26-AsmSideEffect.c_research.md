# Research: sources/llvm-project/clang/test/CodeGen/2010-05-26-AsmSideEffect.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2010-05-26-AsmSideEffect.c`
Purpose: checks ARM inline asm with register variable output emits side-effectful asm call correctly. Key symbol is `register int w0 asm ("0");` and `asm ("ldr %0, [%1]": "=r"(w0): "r"(src));`.
