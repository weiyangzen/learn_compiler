# Research: sources/llvm-project/clang/test/AST/ast-dump-fpfeatures.cpp

Source group: `group-005017-87b6d30f72cd`
Grouped report: `Docs/researches/groups/group-005017-87b6d30f72cd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-fpfeatures.cpp`
- Purpose: AST regression coverage for floating-point semantic flags attached to expressions and statements.
- Important symbols/configuration: mixes `#pragma STDC FP_CONTRACT`, `#pragma STDC FENV_ROUND`, and `#pragma float_control(precise, off)` with ordinary functions, templates, methods, constructors, and `__builtin_convertvector`. Checks assert AST annotations like `FPContractMode`, `ConstRoundingMode`, and `MathErrno` on `CallExpr`, casts, `BinaryOperator`, `CompoundStmt`, and `ConvertVectorExpr`.
- Integration/risk/study notes: this is effectively a contract between semantic pragma handling and AST serialization, including template instantiations inheriting FP state. Risk is scope-handling regressions for pragma state, especially across template instantiation and nested blocks.
