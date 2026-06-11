# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector-constrained.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector-constrained.c`
Purpose: Strict-FP variant for selected SystemZ vector FP builtins on z13. Important symbols are `test_float`, the builtin family around comparisons, tests, sqrt, FMA, fabs/nabs, and rounding, and the expected `llvm.experimental.constrained.*` intrinsics. Integration role is to prove strict exception behavior suppresses unconstrained math lowering while still using target-specific compare/test intrinsics where appropriate. Risk/study note: constrained lowering is subtle; this file is a good reference for which builtins stay target-specific versus becoming generic constrained ops.
