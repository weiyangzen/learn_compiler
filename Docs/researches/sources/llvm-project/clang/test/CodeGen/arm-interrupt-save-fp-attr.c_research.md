# Research: sources/llvm-project/clang/test/CodeGen/arm-interrupt-save-fp-attr.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-interrupt-save-fp-attr.c`
Purpose: IR-level companion to the previous file. The functions must carry both interrupt metadata and `"save-fp"`, with the same AAPCS-versus-APCS calling convention split as plain `interrupt`. Study note: this file proves attribute propagation, while `arm-interrupt-save-fp-attr-status-regs.c` proves backend realization.
