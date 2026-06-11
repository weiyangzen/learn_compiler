# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/SummaryData/LUSummaryConsumer.cpp

Source group: `group-004959-747ae176ad8a`
Grouped report: `Docs/researches/groups/group-004959-747ae176ad8a_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/SummaryData/LUSummaryConsumer.cpp`
- Purpose: converts raw `LUSummary` per-summary `EntitySummary` maps into `SummaryData` objects using registered builders, consuming entries from the LU summary as it goes.
- Important symbols/config: `build(LUDataIterator)`, `build(const SummaryName &)`, `run(ArrayRef<SummaryName>)`, `run() &&`.
- Dependencies: `LUSummaryConsumer.h`, `SummaryDataBuilderRegistry`, `ErrorBuilder`.
- Integration role: post-deserialization transformation layer from generic summary storage to analysis-specific aggregated `SummaryData` instances.
- Risks: destructive behavior is intentional: `build` moves summaries into the builder and erases the source map entry; `run() &&` suppresses errors with `llvm::consumeError`, so failures silently skip analyses in the bulk-consume path.
- Study notes: iterator-advance comment is important; it relies on `std::map` erase invalidating only the erased iterator.
