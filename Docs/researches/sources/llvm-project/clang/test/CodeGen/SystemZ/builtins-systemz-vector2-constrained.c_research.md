# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector2-constrained.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector2-constrained.c`
Purpose: Strict-FP coverage for z14-added vector FP builtins such as min/max, negative FMA forms, sqrt, fabs variants, and float rounding controls. Important symbols are `vd/vf` globals and `test_float`, with expected lowering to constrained minnum/maxnum, constrained FMA/sqrt, and constrained rounding intrinsics. Integration role is the constrained counterpart to the unconstrained z14 builtin coverage. Risk/study note: some immediates still select target intrinsics (`vfidb`/`vfisb` special case), which is easy to miss.
