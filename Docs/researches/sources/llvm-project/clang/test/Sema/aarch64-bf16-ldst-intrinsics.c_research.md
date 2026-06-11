# Research: sources/llvm-project/clang/test/Sema/aarch64-bf16-ldst-intrinsics.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-bf16-ldst-intrinsics.c`
Purpose: immediate-range and constantness checks for AArch64 NEON BF16 lane load/store intrinsics. Important symbols are `vld{1,2,3,4}{,q}_lane_bf16` and `vst{1,2,3,4}{,q}_lane_bf16`, with global `x` used to trigger non-constant errors. Role: semantic checking of lane-immediate arguments, not vector behavior.
