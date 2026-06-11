# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Frontend/TUSummaryExtractorFrontendAction.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Frontend/TUSummaryExtractorFrontendAction.h`
- Purpose: wrapper frontend action that injects SSAF extractor AST consumers alongside an existing action.
- Important symbols: `TUSummaryExtractorFrontendAction`, overridden `CreateASTConsumer`.
- Dependencies/integration/risk: integration point between normal frontend pipelines and TU-summary extraction; correctness depends on consumer composition order with the wrapped action.
