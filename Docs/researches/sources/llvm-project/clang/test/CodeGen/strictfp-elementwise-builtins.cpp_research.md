# Research: sources/llvm-project/clang/test/CodeGen/strictfp-elementwise-builtins.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/strictfp-elementwise-builtins.cpp`
Purpose: regression matrix for strict-FP vector builtins under strict rounding/exception mode. `strict_fadd` is the baseline showing constrained arithmetic; most `strict_elementwise_*` wrappers are checked for constrained intrinsics, while `abs`, `maximum`, and `minimum` intentionally demonstrate broken unconstrained lowering. Study note: this file is documenting known strictfp gaps, not just success cases.
