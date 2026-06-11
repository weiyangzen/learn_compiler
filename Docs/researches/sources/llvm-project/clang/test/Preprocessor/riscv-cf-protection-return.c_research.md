# Research: sources/llvm-project/clang/test/Preprocessor/riscv-cf-protection-return.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/riscv-cf-protection-return.c`
Purpose: checks shadow-stack predefines for RISC-V return protection. It validates that `-fcf-protection=return|full` only defines `__riscv_shadow_stack` when experimental `zicfiss1p0` is enabled, and also confirms `__CET__` is not reused on RISC-V. Dependencies are target triple, `-march`, and experimental-extension gating. Study note: this is a negative-compatibility test as much as a positive one, guarding against x86-style macro leakage.
