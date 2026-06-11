# Research: sources/llvm-project/clang/test/Sema/riscv-asm.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-asm.c`
RISC-V inline-asm/register-variable validation on 32/64-bit targets. It accepts GPR/FPR clobber names and rejects global register variables whose C type size mismatches the hardware register or that bind to unsuitable FP registers. Integration role is target register-name tables and global register variable constraints.
