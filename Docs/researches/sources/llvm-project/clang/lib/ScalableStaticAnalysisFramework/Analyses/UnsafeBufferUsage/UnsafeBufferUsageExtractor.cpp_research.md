# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/UnsafeBufferUsage/UnsafeBufferUsageExtractor.cpp

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/UnsafeBufferUsage/UnsafeBufferUsageExtractor.cpp`
- Purpose: TU-summary extractor that finds unsafe pointer expressions using Clang’s `UnsafeBufferUsage` analysis and translates them into SSAF entity/pointer-level summaries.
- Important symbols: `UnsafeBufferUsageTUSummaryExtractor::extractEntitySummary`, `HandleTranslationUnit`, registry/anchor symbols.
- Dependencies/integration: uses `matchUnsafePointers`, contributor traversal from `findMatchesIn`, and `translateEntityPointerLevel`.
- Risks/study notes: translation failures abort extraction; level-0 results from address-of expressions are filtered out explicitly, so this extractor assumes only positive pointer levels represent actionable unsafe buffers.
