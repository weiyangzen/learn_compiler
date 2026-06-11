# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/TUSummary/TUSummaryBuilder.cpp

Source group: `group-004959-747ae176ad8a`
Grouped report: `Docs/researches/groups/group-004959-747ae176ad8a_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/TUSummary/TUSummaryBuilder.cpp`
- Purpose: low-level mutation helpers for building `TUSummary`.
- Important symbols/config: `addEntity`, `addSummaryImpl`.
- Dependencies: `TUSummaryBuilder.h`, entity/model headers, `TUSummary.h`.
- Integration role: shared builder used by extractors to create stable entity IDs, linkage entries, and per-summary storage.
- Risks: `addEntity` asserts that any previously recorded linkage for an entity matches the new one; inconsistent extractor behavior becomes a hard debug failure. Duplicate summary insertion is not rejected here beyond `try_emplace`’s boolean return.
- Study notes: entity identity is canonicalized through `Summary.IdTable.getId(EN)` before linkage/data insertion, so later analyses can rely on shared IDs.
