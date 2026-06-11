# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_luti2_lane_zt.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_luti2_lane_zt.c`
Purpose: verifies `svluti2_lane_zt_*` scalar-vector lookup intrinsics returning single vectors of many element types from a byte-index vector plus ZT0 state. Dependencies are `<arm_sme.h>`, `__arm_streaming __arm_in("zt0")`, and the expected `llvm.aarch64.sme.luti2.lane.zt.*` typed intrinsics; study note is that all overloads share the same byte-vector source type, so this file mainly checks return-type-driven builtin resolution and lane-immediate encoding.
