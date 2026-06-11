# Research: sources/llvm-project/clang/test/Sema/arm_inline_asm_constraints_no_fp_regs.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm_inline_asm_constraints_no_fp_regs.c`
Negative companion for FP/SIMD register asm constraints when `-fpregs` is disabled. It asserts `w/x/t` constraints become invalid output constraints. Integration is direct feature gating of asm register classes.
