# Research: sources/llvm-project/clang/test/CodeGen/arm64-lanes.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-lanes.c`
Purpose: tests lane extraction intrinsics with explicit BE lane-numbering behavior. Important symbols are `test_vdupb_lane_*`, `test_vduph_lane_*`, `test_vdups_lane_*`, and `test_vdupd_lane_*`; LE expects direct `extractelement`, while BE expects a `shufflevector` reversal before extraction except for single-lane 64-bit vectors. Dependency is `arm_neon.h`. Integration role: captures frontend lowering rules for scalar-lane extraction across endian modes. Risk/study note: BE semantics are easy to get wrong because source-level lane indices are logical, not raw memory order.
