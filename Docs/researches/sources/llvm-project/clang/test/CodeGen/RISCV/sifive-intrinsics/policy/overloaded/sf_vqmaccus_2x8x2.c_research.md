# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccus_2x8x2.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccus_2x8x2.c`
Purpose: Overloaded unsigned-then-signed `vqmaccus` coverage for `2x8x2`. Important symbols are `__riscv_sf_vqmaccus_2x8x2_tu` and `llvm.riscv.sf.vqmaccus.2x8x2.*`, with operand signedness opposite the `su` file. Integration role is to ensure the overloaded API routes to the correct mixed-signedness intrinsic family. Risk/study note: since all IR vectors are integer vectors, intrinsic name checking is the core proof.
