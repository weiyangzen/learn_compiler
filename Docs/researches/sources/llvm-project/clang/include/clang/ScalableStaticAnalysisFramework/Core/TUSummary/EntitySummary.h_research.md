# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/TUSummary/EntitySummary.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/TUSummary/EntitySummary.h`
- Purpose: polymorphic base for per-entity summary payloads extracted from a TU.
- Important symbols: `EntitySummary::getSummaryName()`, helper alias `DerivesFromEntitySummary`.
- Dependencies/integration/risk: summary-kind identity is runtime virtual rather than CRTP/static-only, enabling storage in generic containers.
