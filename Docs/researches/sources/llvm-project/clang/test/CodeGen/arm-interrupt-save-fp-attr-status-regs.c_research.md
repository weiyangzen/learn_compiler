# Research: sources/llvm-project/clang/test/CodeGen/arm-interrupt-save-fp-attr-status-regs.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-interrupt-save-fp-attr-status-regs.c`
Purpose: assembly-level backend test for `interrupt_save_fp`. It proves Cortex-R saves/restores both `fpscr` and `fpexc`, while Cortex-M saves only `fpscr`, with correct push/pop sequencing in both ARM and Thumb modes. Integration is backend prologue/epilogue generation; risk is target-profile-specific state save omissions.
