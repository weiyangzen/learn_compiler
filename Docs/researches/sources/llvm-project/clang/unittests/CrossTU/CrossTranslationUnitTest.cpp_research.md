# Research: sources/llvm-project/clang/unittests/CrossTU/CrossTranslationUnitTest.cpp

Source group: `group-006116-e8ecf8755225`
Grouped report: `Docs/researches/groups/group-006116-e8ecf8755225_research.md`

## `sources/llvm-project/clang/unittests/CrossTU/CrossTranslationUnitTest.cpp`
- Purpose: tests cross-translation-unit function definition loading plus index and invocation-list parsing behavior.
- Important symbols: `CTUASTConsumer` builds temporary source/index/AST files during `HandleTranslationUnit`, calls `CrossTranslationUnitContext::getCrossTUDefinition`, and checks both body import success and parent-map stability. `CTUAction` overrides analyzer CTU thresholds through `AnalyzerOpts`.
- Dependencies/integration: uses `tooling::runToolOnCode`, `tooling::buildASTFromCode`, serialized `ASTUnit::Save`, and CrossTU parsing helpers `createCrossTUIndexString`, `parseCrossTUIndex`, `parseInvocationList`.
- Risks/study notes: test logic is file-system heavy and uses hard-coded USR/index record syntax (`9:c:@F@f#I#`), so it is sensitive to index format changes. Parsing tests emphasize line-numbered errors and ambiguous source-file entries, which are key behaviors for tooling consumers.
