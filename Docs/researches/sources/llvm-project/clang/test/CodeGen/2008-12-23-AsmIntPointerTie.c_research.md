# Research: sources/llvm-project/clang/test/CodeGen/2008-12-23-AsmIntPointerTie.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-12-23-AsmIntPointerTie.c`
Purpose: checks tied inline-asm operands between pointer input and integer output on LP64. Key code is `"=r"(a): "0"(b)`; risk is operand coercion/type tie handling.
