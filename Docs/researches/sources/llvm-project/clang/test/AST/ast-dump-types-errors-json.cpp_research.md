# Research: sources/llvm-project/clang/test/AST/ast-dump-types-errors-json.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-types-errors-json.cpp`
Purpose: validates JSON dumping of types that contain semantic recovery state after an error. The central symbol is `TestContainsErrors = int[sizeof(undef())]`, which should produce `DependentSizedArrayType` with `containsErrors: true`, a `RecoveryExpr`, and an `UnresolvedLookupExpr` with empty `lookups`. Study note: this is a direct test of error-tolerant AST fidelity rather than successful compilation; risk is dependence on recovery-expression structure.
