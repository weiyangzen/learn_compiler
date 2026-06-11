# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/TUSummary/TUSummaryExtractor.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/TUSummary/TUSummaryExtractor.h`
- Purpose: ASTConsumer base for extractors that register entities and attach summaries during TU traversal.
- Important symbols: `addEntity`, `addEntityForReturn`, protected `SummaryBuilder`.
- Dependencies/integration/risk: depends on `NamedDecl`/`FunctionDecl` mapping to `EntityName`; atomic entity+linkage creation is centralized here for extractor subclasses.
