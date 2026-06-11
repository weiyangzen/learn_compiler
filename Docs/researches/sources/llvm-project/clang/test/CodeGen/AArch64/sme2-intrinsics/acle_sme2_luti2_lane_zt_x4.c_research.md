# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_luti2_lane_zt_x4.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_luti2_lane_zt_x4.c`
Purpose: extends `luti2 lane` coverage to `x4` tuple returns, checking the `.zt.x4` intrinsic family and larger aggregate return ABI. Dependencies remain `<arm_sme.h>`, `+sme +sme2`, and `__arm_in("zt0")`; study note is that hard-coded lane `3` here differs from the `x2` and scalar files, so together these LUT tests sample multiple legal immediate ranges rather than just one constant.
