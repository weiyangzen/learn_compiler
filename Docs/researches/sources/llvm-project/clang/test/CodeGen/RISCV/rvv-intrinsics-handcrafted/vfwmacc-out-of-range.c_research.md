# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwmacc-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwmacc-out-of-range.c`
Purpose: negative test for RM checking on widening FP multiply-accumulate intrinsics. Important symbols/config: `__riscv_vfwmacc_{vv,vf}_f32m1_rm` and policy variants; accumulator `vd` is `vfloat32m1_t`, multiplicands are `vfloat16mf2_t` or `_Float16`. Dependencies/integration: stresses builtin signatures where result width differs from multiplicand width. Risks/study notes: tight focus on immediate validation; no positive IR lowering assertions here.
