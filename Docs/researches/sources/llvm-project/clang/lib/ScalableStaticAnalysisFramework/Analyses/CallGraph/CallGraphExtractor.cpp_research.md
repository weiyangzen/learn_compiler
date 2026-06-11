# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/CallGraph/CallGraphExtractor.cpp

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/CallGraph/CallGraphExtractor.cpp`
- Purpose: TU-summary extractor that converts Clang’s `CallGraph` into SSAF `CallGraphSummary` records per callable entity.
- Important symbols: `CallGraphExtractor::HandleTranslationUnit`, `handleCallGraphNode`, registry registration via `TUSummaryExtractorRegistry::Add`, anchor `CallGraphExtractorAnchorSource`.
- Dependencies/integration: builds on `clang::CallGraph`, `AnalysisDeclContext::getFunctionName`, `TUSummaryExtractor::addEntity`, and `TUSummaryBuilder::addSummary`.
- Risks/study notes: code asserts away known `CallGraph` limitations: no primary templates, no indirect calls, no ObjC message calls; virtual methods are separated into `VirtualCallees` instead of `DirectCallees`.
