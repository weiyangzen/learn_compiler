# Research: sources/llvm-project/clang/test/CodeGen/strictfp_builtins.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/strictfp_builtins.c`
Purpose: verifies builtin math/classification lowering honors AST-local strict exception behavior from `#pragma float_control(except, on)`, not just the global `-ffp-exception-behavior=maytrap`. Macro `P` formats builtin results through `p`, and functions cover `fpclassify`, `isinf`, `isfinite`, `isnan`, `isnormal`, and `isinf_sign` for several FP types. Risk is using unconstrained comparisons or wrong `llvm.is.fpclass` masks under strict mode.
