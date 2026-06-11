# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/Concept.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/Concept.cpp`
Purpose: broad C++20 concepts traversal coverage. Key symbols: `ConceptVisitor` counters for `ConceptSpecializationExpr`, `TypeConstraint`, `Requirement`, and `ConceptReference`, plus `VisitDeclOnlyOnce` preventing duplicate traversal through `AutoType`/`AutoTypeLoc`. Deps: `TestVisitor.h`, AST concept headers. Role: fixes which concept-related structures are traversed in implicit vs non-implicit mode and guards against repeated visits through constrained auto types. Risks/study notes: counter-based tests capture presence/counts, not exact ordering.
