# Research: sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Registries/MockSummaryExtractor2.cpp

Source group: `group-006126-62e334545217`
Grouped report: `Docs/researches/groups/group-006126-62e334545217_research.md`

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Registries/MockSummaryExtractor2.cpp`
- Purpose: same pattern as extractor 1, but with distinct names/messages for multi-extractor tests.
- Important symbols: `MockSummaryExtractor2`, `RegisterExtractor`, and anchor `SSAFMockSummaryExtractor2AnchorSource`.
- Dependencies: same as `MockSummaryExtractor1.cpp`.
- Integration role: gives registry tests at least two independent extractors to enumerate and multiplex.
- Risks: same `static_cast` assumption to `MockTUSummaryBuilder`.
- Study notes: behavior is intentionally symmetric with extractor 1 so ordering/multiplex behavior is easy to compare.
