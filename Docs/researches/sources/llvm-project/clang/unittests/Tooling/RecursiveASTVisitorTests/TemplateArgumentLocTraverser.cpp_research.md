# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/TemplateArgumentLocTraverser.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/TemplateArgumentLocTraverser.cpp`
Purpose: checks `TraverseTemplateArgumentLoc` sees default template-template arguments. Key symbols: `TemplateArgumentLocTraverser` printing the argument with the current policy. Deps: `TestVisitor.h`. Role: ensures source-located template arguments are exposed through the traverser hook, not just their semantic types. Risks/study notes: printed argument text is part of the assertion.
