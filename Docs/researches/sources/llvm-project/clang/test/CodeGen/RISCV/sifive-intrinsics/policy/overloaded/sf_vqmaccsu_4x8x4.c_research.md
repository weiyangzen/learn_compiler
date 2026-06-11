# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccsu_4x8x4.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccsu_4x8x4.c`
Purpose: `4x8x4` counterpart for the `su` family. Important symbols are `__riscv_sf_vqmaccsu_4x8x4_tu` and `llvm.riscv.sf.vqmaccsu.4x8x4.*`; the `vs2` LMUL ladder matches the alternate packing scheme. Integration role is identical to the previous file but across the `qoq` extension path. Risk/study note: failure modes are mostly header/backend naming mismatches rather than IR type mismatches.
