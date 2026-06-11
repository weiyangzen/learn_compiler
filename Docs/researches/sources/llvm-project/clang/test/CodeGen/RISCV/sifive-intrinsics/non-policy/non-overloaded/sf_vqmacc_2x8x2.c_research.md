# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/sf_vqmacc_2x8x2.c

Source group: `group-005711-8f3bb97e96e2`
Grouped report: `Docs/researches/groups/group-005711-8f3bb97e96e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/sf_vqmacc_2x8x2.c`
This file verifies unmasked SiFive quantized/matrix accumulate wrappers `__riscv_sf_vqmacc_2x8x2_i32m*` for `+xsfvqmaccdod`, accumulating `i8` vectors into `i32` destinations. Integration centers on correct LMUL scaling from `vint8m1_t`/`vint8m{1,2,4,8}_t` into `llvm.riscv.sf.vqmacc.2x8x2.*` plus the fixed control immediate `3`; the main study note is operand-shape selection by suffix, while risk is that only one signedness family and non-policy path are covered.
