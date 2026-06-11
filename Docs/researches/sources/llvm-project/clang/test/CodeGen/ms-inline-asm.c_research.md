# Research: sources/llvm-project/clang/test/CodeGen/ms-inline-asm.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-inline-asm.c`
Purpose: broad core suite for MS inline asm lowering. It covers empty/multi-line blocks, comments, outputs, inferred operand sizes, directives (`_emit`, `align`), `offset`, `LENGTH/TYPE/SIZE`, labels, special regs/instructions, field offsets, and clobber synthesis across `t1`-`t47`. Integration role is the main `-fasm-blocks` frontend path; risk surface is large because many parser, semantic, and IR-lowering cases are encoded here.
