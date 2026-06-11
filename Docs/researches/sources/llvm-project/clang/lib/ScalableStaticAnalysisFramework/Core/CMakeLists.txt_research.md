# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/CMakeLists.txt

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/CMakeLists.txt`
- Purpose: builds the SSAF core library containing model types, serialization, extractor/analysis registries, entity linking, and driver utilities.
- Important config: links `clangAST` and `clangUnifiedSymbolResolution`; source list shows core subsystems like `EntityLinker`, `Serialization/JSONFormat`, `TUSummary`, `WholeProgramAnalysis`.
- Integration/risk: this library is the backbone for the analysis-side code above; missing source registration here would break runtime registry discovery and serialization support.
