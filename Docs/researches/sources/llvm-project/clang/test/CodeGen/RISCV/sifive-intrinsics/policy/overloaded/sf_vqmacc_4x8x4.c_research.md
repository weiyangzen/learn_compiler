# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmacc_4x8x4.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmacc_4x8x4.c`
Purpose: Same as above for `4x8x4` and `+xsfvqmaccqoq`. Important symbols are the overloaded wrappers and `llvm.riscv.sf.vqmacc.4x8x4.*` calls with progressively larger destination vectors. Integration role is to cover the alternate operand packing ratio and ensure correct intrinsic suffixing. Risk/study note: there is no masked or explicit-policy matrix here, only `_tu`.
