# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccus_4x8x4.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccus_4x8x4.c`
Purpose: Same pattern as above, but for `4x8x4` forms gated by `+xsfvqmaccqoq`. Important symbols are `__riscv_sf_vqmaccus_4x8x4_i32m*_tu` and `@llvm.riscv.sf.vqmaccus.4x8x4.*`, with the type ladder proving the expected `vs2` LMUL contraction/expansion across `mf2`..`m4`. Integration role is to pin the non-overloaded API spelling to exact intrinsic names and vector shapes. Risk/study note: the test is structurally repetitive, so regressions in unsupported type combinations outside these four cases would not be caught here.
