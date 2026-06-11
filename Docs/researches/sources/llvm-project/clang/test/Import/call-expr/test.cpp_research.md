# Research: sources/llvm-project/clang/test/Import/call-expr/test.cpp

Source group: `group-005827-680b3f1c2f4b`
Grouped report: `Docs/researches/groups/group-005827-680b3f1c2f4b_research.md`

## `sources/llvm-project/clang/test/Import/call-expr/test.cpp`
Purpose: checks imported call expressions retain ADL classification. Important checks: `CallExpr ... adl` and `CXXOperatorCallExpr ... '+' adl` in the dumped AST for imported `f()`. Integration role: importer regression around lookup kind and operator-call representation. Risk/study note: relies on AST dump annotations, not semantic execution.
