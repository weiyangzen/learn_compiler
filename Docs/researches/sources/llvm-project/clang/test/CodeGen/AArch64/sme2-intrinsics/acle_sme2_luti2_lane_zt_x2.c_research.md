# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_luti2_lane_zt_x2.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_luti2_lane_zt_x2.c`
Purpose: same `luti2 lane` family but for `x2` tuple returns, proving that tuple-valued ACLE calls map to `.zt.x2` LLVM intrinsics across integer, float, bfloat, and mf8 types. Integration role is tuple ABI coercion validation with ZT0 input state, and the main risk/study note is that the file uses identical source names to the single-return version, so only the manifest path distinguishes the tuple-width variant during research.
