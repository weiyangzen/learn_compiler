# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CXXMethodDecl.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CXXMethodDecl.cpp`
Purpose: checks defaulted method/function bodies are only traversed when implicit code is enabled. Key symbols: `CXXMethodDeclVisitor`, `VisitDeclRefExpr`, `VisitParmVarDecl`, and loops over `VisitImplCode`. Deps: `TestVisitor.h`, `clang/AST/Expr.h`. Role: documents the implicit-body policy for defaulted move assignment and defaulted comparison operator generation. Risks/study notes: important if changing synthesized-body materialization; assertions distinguish parameter visitation from body visitation.
