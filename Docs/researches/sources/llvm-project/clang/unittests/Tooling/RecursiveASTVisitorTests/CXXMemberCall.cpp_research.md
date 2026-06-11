# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CXXMemberCall.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/CXXMemberCall.cpp`
Purpose: verifies `CXXMemberCallExpr` visitation inside template instantiations/specializations. Key symbols: `CXXMemberCallVisitor` and cases for function templates, nested templates, partial specializations, and explicit specialization. Deps: `TestVisitor.h`. Role: ensures instantiated bodies still expose member-call nodes with resolved `MethodDecl`s. Risks/study notes: all tests are positive instantiation paths.
