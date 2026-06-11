# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTestPostOrderVisitor.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTestPostOrderVisitor.cpp`
Purpose: verifies `shouldTraversePostOrder()` toggles visit order. Key symbols: `RecordingVisitor`, `VisitedNodes`, and visit hooks for unary/binary ops, literals, decls, records, return statements, and template parm types. Deps: `CRTPTestVisitor.h`. Role: locks in preorder vs postorder callback sequencing across mixed stmt/decl trees. Risks/study notes: order expectations are intentionally brittle; any traversal algorithm refactor should compare against this file early.
