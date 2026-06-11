# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/DeclRefExpr.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/DeclRefExpr.cpp`
Purpose: regression coverage for `DeclRefExpr` across template args, range-for, lambdas, extensions, and block captures. Key symbols: `DeclRefExprVisitor` and implicit-code toggling for lambda capture init. Deps: `TestVisitor.h`. Role: documents where references appear in the AST, including implicit capture initialization when enabled. Risks/study notes: one disabled FIXME indicates a known AST limitation around template-argument visitation in instantiations.
