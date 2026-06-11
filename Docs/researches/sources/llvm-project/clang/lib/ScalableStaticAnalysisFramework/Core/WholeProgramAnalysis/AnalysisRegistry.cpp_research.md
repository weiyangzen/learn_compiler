# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisRegistry.cpp

Source group: `group-004959-747ae176ad8a`
Grouped report: `Docs/researches/groups/group-004959-747ae176ad8a_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisRegistry.cpp`
- Purpose: registry implementation for whole-program analyses.
- Important symbols/config: `SSAFAnalysisRegistryAnchorSource`, `LLVM_DEFINE_REGISTRY(RegistryT)`, static `getAnalysisNames`, `contains`, `names`, `instantiate`.
- Dependencies: `AnalysisRegistry.h`, `ErrorBuilder`, LLVM registry/algorithms.
- Integration role: central discovery/factory mechanism used by `AnalysisDriver` and plugin analyses.
- Risks: two sources of truth exist: the LLVM registry entries and the separate static `std::vector<AnalysisName>` returned by `names()`. The visible code only shows lookup against registry entries; correctness depends on registration code also populating `getAnalysisNames()`.
- Study notes: unlike other registries, unknown analysis instantiation returns a proper `llvm::Error` rather than asserting.
