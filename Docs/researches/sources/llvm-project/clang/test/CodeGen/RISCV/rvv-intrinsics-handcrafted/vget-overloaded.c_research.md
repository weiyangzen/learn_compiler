# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vget-overloaded.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vget-overloaded.c`
Purpose: positive IRGen test for overloaded `vget` helpers. Important symbols/config: generic calls like `__riscv_vget_i8m1(src, 0)` are checked to lower to `llvm.vector.extract.*`; runs with `-emit-llvm`, `opt -passes=mem2reg`, and `FileCheck`. Dependencies/integration: validates overload resolution in `<riscv_vector.h>` and Clang lowering to generic LLVM vector extract rather than a target-specific intrinsic. Risks/study notes: every function ignores its `index` parameter and hardcodes `0`, so only first-slice extraction is checked.
