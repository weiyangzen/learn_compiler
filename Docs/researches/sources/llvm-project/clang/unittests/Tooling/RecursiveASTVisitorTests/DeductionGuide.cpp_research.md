# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/DeductionGuide.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/DeductionGuide.cpp`
Purpose: tests visitation of explicit and synthesized deduction guides. Key symbols: `DeductionGuideVisitor`, `ShouldVisitTemplateInstantiations = false`, and printed `CXXDeductionGuideDecl` text. Deps: `TestVisitor.h`. Role: distinguishes user-written guides from alias-synthesized implicit guides based on implicit-code mode. Risks/study notes: expected text comes from `Decl::print`, so formatting changes can break the test.
