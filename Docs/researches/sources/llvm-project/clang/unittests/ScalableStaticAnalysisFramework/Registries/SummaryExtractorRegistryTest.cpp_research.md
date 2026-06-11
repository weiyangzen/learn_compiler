# Research: sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Registries/SummaryExtractorRegistryTest.cpp

Source group: `group-006126-62e334545217`
Grouped report: `Docs/researches/groups/group-006126-62e334545217_research.md`

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Registries/SummaryExtractorRegistryTest.cpp`
- Purpose: tests TU summary extractor registry membership, enumeration, instantiation, lifetime events, and multiplexed execution.
- Important symbols: `makeFakeSummary()`, tests for `isTUSummaryExtractorRegistered`, registry entry enumeration, instantiation of each extractor, and `InvokingExtractors` via `MultiplexConsumer`.
- Dependencies: `MockTUSummaryBuilder`, `ExtractorRegistry`, Clang `MultiplexConsumer`, `tooling::buildASTFromCode`.
- Integration role: verifies the extractor registry returns real `ASTConsumer` instances that can be executed against a parsed AST.
- Risks: destruction order after `MultiplexConsumer` scope exit is intentionally non-deterministic, so the test only checks message presence/count.
- Study notes: constructor messages are consumed before running the AST to separate lifetime phases cleanly.
