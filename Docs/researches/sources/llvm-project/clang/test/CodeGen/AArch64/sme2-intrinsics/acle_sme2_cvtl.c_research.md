# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_cvtl.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_cvtl.c`
Purpose: minimal CodeGen test for the SME/SME-F16 `svcvtl_f32_f16_x2` ACLE wrapper, verifying widening conversion from `svfloat16_t` to `svfloat32x2_t` lowers to `@llvm.aarch64.sve.fcvtl.widen.x2.nxv4f32`. Important pieces are the `RUN` matrix for C/C++ and overloaded/non-overloaded forms, `__arm_streaming` on the test function, and the `SVE_ACLE_FUNC` macro; dependency is `<arm_sme.h>`, and the main risk/study point is that this file only checks one positive lowering path, so naming/feature gating regressions outside this exact signature would not be covered.
