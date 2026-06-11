# Research: sources/llvm-project/clang/test/Sema/builtin-unary-fp.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-unary-fp.c`
Purpose: baseline unary floating-point builtin validation. It checks correct use of `__builtin_isfinite/isinf/isinf_sign/isnan/isnormal` and `__builtin_fpclassify`, plus wrong-type and wrong-arity diagnostics and an implicit-conversion warning among classifier result arguments. Integration role: compact smoke test for classic FP classification builtins.
