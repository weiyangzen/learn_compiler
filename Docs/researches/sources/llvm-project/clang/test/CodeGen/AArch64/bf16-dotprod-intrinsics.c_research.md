# Research: sources/llvm-project/clang/test/CodeGen/AArch64/bf16-dotprod-intrinsics.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/bf16-dotprod-intrinsics.c`
Purpose: extensive NEON BF16 intrinsic lowering test for dot-product, matrix multiply, and lane forms. Important symbols are functions `test_vbfdot_*`, `test_vbfmmlaq_f32`, `test_vbfmlalbq_*`, `test_vbfmlaltq_*`, and checks for `llvm.aarch64.neon.*`; integration is Arm intrinsic builtin mapping.
