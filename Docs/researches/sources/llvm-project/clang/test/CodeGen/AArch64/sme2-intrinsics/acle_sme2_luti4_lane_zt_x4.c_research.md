# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_luti4_lane_zt_x4.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_luti4_lane_zt_x4.c`
Purpose: tuple-return (`x4`) `luti4 lane` coverage, with the same typed families but larger aggregates and a few explicitly spelled LLVM `define` signatures in checks. Important symbols are the typed return structs in FileCheck expectations and `__arm_in("zt0")`; study note is that this file is especially ABI-relevant because it checks full aggregate return signatures instead of only the call site.
