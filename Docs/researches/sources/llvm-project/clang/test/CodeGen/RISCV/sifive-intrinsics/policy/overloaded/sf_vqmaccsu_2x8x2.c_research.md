# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccsu_2x8x2.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccsu_2x8x2.c`
Purpose: Tests signed-then-unsigned operand ordering for `__riscv_sf_vqmaccsu_2x8x2_tu`. Important symbols are the `su` API family and `llvm.riscv.sf.vqmaccsu.2x8x2.*` intrinsics, especially the swapped signedness of `vs1`/`vs2` compared with neighboring tests. Integration role is to ensure overload resolution and intrinsic naming preserve operand signedness order, not just element widths. Risk/study note: because IR types are all `i8`, only the chosen intrinsic name proves the signedness contract.
