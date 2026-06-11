# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmacc_2x8x2.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmacc_2x8x2.c`
Purpose: Overloaded signed-signed vector quad multiply-accumulate coverage for `2x8x2`. Important symbols are `__riscv_sf_vqmacc_2x8x2_tu` and `llvm.riscv.sf.vqmacc.2x8x2.*`; type progression across `m1`..`m8` checks LMUL-sensitive overload selection. Integration role is to bind the overloaded C API to the right intrinsic family for signed operands. Risk/study note: this does not compare behavior against the `u`, `su`, or `us` families, only the selected lowering.
