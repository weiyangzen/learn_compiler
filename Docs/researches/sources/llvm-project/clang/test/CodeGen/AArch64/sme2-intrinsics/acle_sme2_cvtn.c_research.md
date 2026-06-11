# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_cvtn.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_cvtn.c`
Purpose: coverage for narrowing and saturating narrowing SME2 ACLE intrinsics across float, bfloat16, signed, unsigned, and signed-to-unsigned cases, checking lowering to `fcvtn`, `bfcvtn`, `uqcvtn`, `sqcvtn`, and `sqcvtun` LLVM intrinsics. Key configuration is `+sme +sme2`, overloaded-form macro expansion, and `__arm_streaming`; integration role is validating Clang builtin selection and ABI coercion for tuple arguments (`x2`/`x4`), with the main risk being broad but still pattern-based coverage that assumes lane counts and exact intrinsic spellings remain stable.
