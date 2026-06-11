# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/TUSummary/ExtractorRegistry.cpp

Source group: `group-004959-747ae176ad8a`
Grouped report: `Docs/researches/groups/group-004959-747ae176ad8a_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/TUSummary/ExtractorRegistry.cpp`
- Purpose: registry implementation for TU summary extractors.
- Important symbols/config: `LLVM_DEFINE_REGISTRY(clang::ssaf::TUSummaryExtractorRegistry)`, `isTUSummaryExtractorRegistered`, `makeTUSummaryExtractor`, `printAvailableTUSummaryExtractors`.
- Dependencies: `ExtractorRegistry.h`, `TUSummaryExtractor.h`, LLVM registry.
- Integration role: enables frontend-driven selection of extractor AST consumers by summary name.
- Risks: `makeTUSummaryExtractor` asserts on unknown names, so validation must happen beforehand; registry iteration is linear.
- Study notes: mirrors `SerializationFormatRegistry.cpp` closely, reinforcing the framework’s registry-heavy extension model.
