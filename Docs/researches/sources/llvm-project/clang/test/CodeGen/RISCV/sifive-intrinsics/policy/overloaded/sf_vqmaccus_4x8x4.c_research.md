# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccus_4x8x4.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccus_4x8x4.c`
Purpose: `4x8x4` overloaded mixed-signedness `us` coverage. Important symbols are the four wrappers and `llvm.riscv.sf.vqmaccus.4x8x4.*` calls. Integration role is to complete the matrix of signedness variants for the `qoq` shape. Risk/study note: the test is intentionally narrow and repetitive; bugs in unsupported LMULs or mask forms would need separate coverage.
