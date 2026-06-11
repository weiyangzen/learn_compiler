# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_fmlas16.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_fmlas16.c`
Purpose: large ABI-sensitive CodeGen test for SME ZA-targeting fused multiply-add/subtract families on f16 and bf16, covering single-source, multi-source, and lane forms over `vg1x2`/`vg1x4`. Important symbols are `SME_ACLE_FUNC`, `__arm_streaming __arm_inout("za")`, `-fclang-abi-compat=latest`, required features `+sme-b16b16 +sme-f16f16` plus an assembly-only run with `+sme2p1`; its integration role is validating argument coercion and exact intrinsic selection for ZA stateful operations, with risks around high duplication, hard-coded lane literal `7`, and sensitivity to ABI naming changes.
