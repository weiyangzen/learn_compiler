# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Plugins/ExamplePlugin/AnalysisResults.h

Source group: `group-004959-747ae176ad8a`
Grouped report: `Docs/researches/groups/group-004959-747ae176ad8a_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Plugins/ExamplePlugin/AnalysisResults.h`
- Purpose: defines example plugin analysis result payload types shared across plugin analyses/codecs.
- Important symbols/config: `TagsAnalysisResult` with `std::vector<std::string> Tags`, `PairsAnalysisResult` with `std::vector<std::pair<EntityId, int>> PairCounts`, each with static `analysisName()`.
- Dependencies: SSAF `EntityId`, `AnalysisName`, `AnalysisResult`, STL containers.
- Integration role: shared type declarations used by example summary and derived analyses plus JSON result codec registrations.
- Risks: analysis names are stringly typed and must exactly match registry/codec expectations.
- Study notes: result types are plain data carriers; serialization logic lives in the `.cpp` analysis files rather than here.
