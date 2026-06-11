# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_luti4_zt.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_luti4_zt.c`
Purpose: tests non-lane `svluti4_zt_*_x4` operations that take an `svuint8x2_t` operand pair and return `x4` tuples, gated by `+sme-lutv2`. Dependencies include `<arm_sme.h>`, ZT0 input state, and `llvm.aarch64.sme.luti4.zt.x4.*`; study note is that this is the only file here exercising the `sme-lutv2` feature flag and the non-lane LUT form, so it is the key reference for feature-specific LUT lowering rather than the lane-based variants.
