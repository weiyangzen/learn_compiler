# Research: sources/llvm-project/clang/unittests/Tooling/LexicallyOrderedRecursiveASTVisitorTest.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/LexicallyOrderedRecursiveASTVisitorTest.cpp`
Purpose: tests lexical-order traversal rather than purely semantic traversal. Key symbols: `LexicallyOrderedDeclVisitor`, `DummyMatchVisitor`, path construction from `TraversalStack`, and optional declaration/statement indices. Deps: `LexicallyOrderedRecursiveASTVisitor`, `TestVisitor.h`, Objective-C/C++ AST nodes. Role: verifies declarations inside implementations/categories/templates/operator-call statements are visited in source order and still route through overridden traversal hooks. Risks/study notes: expected path/index strings are tightly coupled to traversal internals; useful when changing lexical traversal code or data-recursion handling.
