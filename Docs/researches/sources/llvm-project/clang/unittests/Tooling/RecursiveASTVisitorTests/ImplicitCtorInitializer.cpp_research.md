# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/ImplicitCtorInitializer.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/ImplicitCtorInitializer.cpp`
Purpose: checks traversal policy for implicit `CXXCtorInitializer`s. Key symbols: `CXXCtorInitializerVisitor`, `VisitedImplicitInitializer`, and overridden `TraverseConstructorInitializer`. Deps: `TestVisitor.h`. Role: demonstrates that explicit initializers are always visited and implicit base/member initializers only when implicit code is enabled. Risks/study notes: source-location matching still uses the written initializer case; implicit detection is via `!Init->isWritten()` side state.
