# Research: sources/llvm-project/clang/test/CodeGen/asm_arm64.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asm_arm64.c`
Purpose: AArch64 inline asm coverage for integer/floating register constraints, `%w0` width modifiers, clobbers, and `Q` memory constraints. Important symbols are `t1`-`t6`. Integration role is AArch64 operand formatting and constraint lowering; risk is wrong register width selection or mis-lowered memory constraints.
