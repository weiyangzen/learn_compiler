# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccu_4x8x4.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccu_4x8x4.c`
Purpose: `4x8x4` version of overloaded `vqmaccu`. Important symbols mirror the prior file but target `llvm.riscv.sf.vqmaccu.4x8x4.*` under `+xsfvqmaccqoq`. Integration role is to ensure the `u` family is implemented consistently across both shape variants. Risk/study note: only RV64 IR is checked; no RV32 coverage is present.
