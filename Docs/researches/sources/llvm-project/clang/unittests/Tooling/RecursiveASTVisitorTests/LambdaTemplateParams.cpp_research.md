# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/LambdaTemplateParams.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/LambdaTemplateParams.cpp`
Purpose: verifies explicit lambda template parameters are visited and not marked implicit. Key symbols: `LambdaTemplateParametersVisitor` with visit hooks for type, non-type, and template-template params. Deps: `TestVisitor.h`. Role: covers C++20 generic lambdas with explicit template heads. Risks/study notes: does not inspect invented `auto` parameters.
