# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/TUSummary/ExtractorRegistry.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/TUSummary/ExtractorRegistry.h`
- Purpose: registry utilities for TU extractors.
- Important symbols: `isTUSummaryExtractorRegistered`, `makeTUSummaryExtractor`, `printAvailableTUSummaryExtractors`, `TUSummaryExtractorRegistry`.
- Dependencies/integration/risk: registry entries are keyed by summary name and constructed with a `TUSummaryBuilder&`; comments again emphasize anchor-based force-linking.
