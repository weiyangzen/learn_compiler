# Research: sources/llvm-project/clang/test/SemaTemplate/template-id-printing.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/template-id-printing.cpp`
Purpose: AST-printing test ensuring template-id syntax is preserved correctly in printed output across expression node kinds. It covers qualified `DeclRefExpr`, `MemberExpr`, unresolved lookups, and dependent-scope forms. Integration role is printer stability, not semantic correctness; FileCheck anchors exact textual forms like `template foo<int>`.
