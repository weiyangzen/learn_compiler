# Research: sources/llvm-project/clang/test/CodeGen/X86/mmx-inline-asm.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/mmx-inline-asm.c`
Purpose: validates successful inline asm using MMX `y` constraints with seven outputs and one input. Important symbols are `__m64` temporaries and the inline asm block moving `%7` into `%0`..`%6`; the top-level check expects a tuple-like aggregate of seven `<1 x i64>` values in IR. Integration role: guards operand packing and register-class handling for MMX asm operands. Risk/study note: useful contrast with the previous error test; it confirms the accepted size/class boundary.
