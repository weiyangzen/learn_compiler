# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_luti4_lane_zt_x2.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_luti4_lane_zt_x2.c`
Purpose: tuple-return (`x2`) coverage for `svluti4_lane_zt_*`, ensuring Clang emits `.zt.x2` lookup intrinsics with correct aggregate return shapes. Dependencies are minimal beyond `<arm_sme.h>` and ZT0 state annotations; risk/study note is that these LUT tuple tests are structurally repetitive, so they are strong against accidental type-mapping regressions but weak at documenting semantic differences beyond return arity.
