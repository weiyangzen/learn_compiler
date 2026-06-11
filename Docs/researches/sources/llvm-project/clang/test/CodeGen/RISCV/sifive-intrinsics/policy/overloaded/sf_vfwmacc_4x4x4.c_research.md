# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfwmacc_4x4x4.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfwmacc_4x4x4.c`
Purpose: Tests overloaded widening fused multiply-accumulate for BF16 inputs under `+zvfbfmin` and `+xsfvfwmaccqqq`. Important symbols are `__riscv_sf_vfwmacc_4x4x4_tu` and the `llvm.riscv.sf.vfwmacc.4x4x4.*` intrinsics returning widened `f32` vectors from BF16 sources. Integration role: verify both SiFive extension gating and cross-type widening behavior through overload resolution. Risk/study note: only `_tu` is covered, and only BF16-to-F32 widening paths visible here.
