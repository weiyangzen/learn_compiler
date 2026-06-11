# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector2.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector2.c`
Purpose: Positive z14 vector2 codegen suite. Important symbols are grouped test functions covering `vbperm`, `vlrl/vstrl`, `vmslg`, double/float max-min, extra compare/test builtins, sqrt/FMA, fabs/nabs, and FP rounding controls, with checks against either generic LLVM FP intrinsics or `llvm.s390.*` intrinsics depending on the immediate. Integration role is feature-increment coverage beyond the base z13 vector set. Risk/study note: studying the `imm=4` versus other immediates is important because it changes lowering from target-specific to generic minnum/maxnum operations.
