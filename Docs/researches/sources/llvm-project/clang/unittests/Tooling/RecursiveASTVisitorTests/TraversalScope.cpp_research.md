# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/TraversalScope.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/TraversalScope.cpp`
Purpose: validates `ASTContext::setTraversalScope()` is honored by RAV. Key symbols: custom `Visitor`, direct AST construction via `buildASTFromCode`, and scope restriction to `Bar`. Deps: `TestVisitor.h`, `ASTUnit`. Role: shows translation-unit visitation still occurs, but named-decl traversal is limited to the selected subtree. Risks/study notes: valuable when modifying top-level traversal entry points or scope filtering.
