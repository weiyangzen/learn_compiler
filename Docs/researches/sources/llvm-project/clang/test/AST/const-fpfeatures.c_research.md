# Research: sources/llvm-project/clang/test/AST/const-fpfeatures.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/const-fpfeatures.c`
LLVM IR regression for constant evaluation under `#pragma STDC FENV_ROUND` in C. It covers scalar, complex, integer-to-float, vector literals, and `__builtin_convertvector`, verifying that compile-time folded constants honor upward/downward rounding; this is more about constant evaluator/codegen interaction than AST shape.
