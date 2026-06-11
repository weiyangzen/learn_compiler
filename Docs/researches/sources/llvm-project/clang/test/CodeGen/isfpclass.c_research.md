# Research: sources/llvm-project/clang/test/CodeGen/isfpclass.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/isfpclass.c`
Purpose: validates lowering of `__builtin_isfpclass` and related builtins across scalar/vector FP types and strict-FENV mode. Important functions compare fast lowering (`fcmp`, `fabs`) versus strict lowering through `llvm.is.fpclass.*`, covering masks like finite, NaN, SNaN, zero, and wrappers `__builtin_isnan/isinf/isfinite/isnormal`. Dependencies are AArch64, optimization, vector ext types, and strict floating-point environment handling. Integration role: ties semantic builtins to either canonical compares or target-independent intrinsics depending on FP mode. Risk/study note: strict mode intentionally suppresses algebraic rewrites.
