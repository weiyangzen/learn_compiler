# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_fp_dots.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_fp_dots.c`
Purpose: validates non-FP8 floating-point dot-product ACLE lowering for half and bfloat16, covering multi/multi, multi/single, and indexed-lane forms into ZA32 accumulators. Important symbols are `SVE_ACLE_FUNC`, `__arm_streaming __arm_inout("za")`, and IR targets like `llvm.aarch64.sme.fdot.*`; integration role is frontend builtin dispatch for tuple-typed operands, while the main study point is that lane immediates are encoded as constants (`3`) and tuple arity determines distinct intrinsic families.
