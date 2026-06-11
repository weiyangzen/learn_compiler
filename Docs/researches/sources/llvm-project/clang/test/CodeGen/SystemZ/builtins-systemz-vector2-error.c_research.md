# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector2-error.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector2-error.c`
Purpose: Negative diagnostic coverage for z14 vector2 builtins with immediate ranges, including `vmslg`, max/min controls, and FP test/round controls. Important symbols are `test_integer` and `test_float`; each verifies constant-range enforcement. Integration role is sema validation for the newer builtin set. Risk/study note: this pairs naturally with the positive z14 files when studying legal operand domains.
