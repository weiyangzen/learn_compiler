# Research: sources/llvm-project/clang/test/Sema/uninit-variables-riscv-vector.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/uninit-variables-riscv-vector.c`
- Purpose: ensures uninitialized-use analysis works for RISC-V vector intrinsic values.
- Important symbols/configuration: `__rvv_int32m1_t x,y,z,w,X` and `__riscv_vxor_vv_i32m1`.
- Dependencies/integration: `-target-feature +v` plus `#pragma clang riscv intrinsic vector`.
- Risks/study notes: regression coverage for non-scalar local variables and target-specific builtin types.
