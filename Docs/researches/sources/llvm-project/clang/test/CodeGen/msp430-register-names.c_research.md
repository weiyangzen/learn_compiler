# Research: sources/llvm-project/clang/test/CodeGen/msp430-register-names.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/msp430-register-names.c`
Purpose: checks inline-asm clobber-name normalization for MSP430 registers. `r0`-`r3` must map to target names `pc`, `sp`, `sr`, `cg`, and `r4`-`r15` remain numeric. Integration role is frontend-to-target register naming; risk is silently ignored clobbers.
