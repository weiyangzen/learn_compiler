# Research: sources/llvm-project/clang/test/CodeGen/complex-strictfp.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/complex-strictfp.c`
- Purpose: validates strict floating-point codegen for complex operations under local FP environment controls, ensuring constrained intrinsics carry AST-derived metadata rather than global defaults.
- Important symbols/configuration: `#pragma float_control(except, on)` and `#pragma STDC FENV_ROUND FE_UPWARD`; globals `g1`, `g2`, `cf`, `D`; tests `test3a`-`test3e`, `t1`, `t2`, `t91`, `t92`.
- Dependencies/integration/risk/study notes: depends on LLVM constrained intrinsics such as `llvm.experimental.constrained.fadd`, `fpext`, `fptrunc`; complex division still goes through `__divdc3`, but surrounding conversions/truncations must be strict; good study file for how strictfp interacts with mixed complex/scalar expressions and conditional promotion.
