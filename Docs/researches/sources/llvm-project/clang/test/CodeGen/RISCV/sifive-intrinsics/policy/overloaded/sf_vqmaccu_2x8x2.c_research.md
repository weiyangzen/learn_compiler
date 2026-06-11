# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccu_2x8x2.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccu_2x8x2.c`
Purpose: Unsigned-unsigned `vqmaccu` coverage for `2x8x2`. Important symbols are `__riscv_sf_vqmaccu_2x8x2_tu` and `llvm.riscv.sf.vqmaccu.2x8x2.*`; all inputs are unsigned while the accumulator/result stays signed `i32`. Integration role is to validate the `u` family in the overloaded header matrix. Risk/study note: arithmetic saturation/overflow semantics are not observable here.
