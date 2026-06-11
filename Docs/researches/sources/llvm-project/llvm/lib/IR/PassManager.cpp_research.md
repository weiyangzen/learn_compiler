# Research: sources/llvm-project/llvm/lib/IR/PassManager.cpp

Source group: `group-006352-19aa634f9542`
Grouped report: `Docs/researches/groups/group-006352-19aa634f9542_research.md`

## `sources/llvm-project/llvm/lib/IR/PassManager.cpp`
Purpose: new pass manager core IR-unit glue for module/function analysis proxies and module-to-function pass adaptation. Important symbols: explicit template instantiations, `FunctionAnalysisManagerModuleProxy::Result::invalidate`, `ModuleToFunctionPassAdaptor::run/printPipeline`, and stack-trace IR printers.
Dependencies/integration: bridges `ModuleAnalysisManager`, `FunctionAnalysisManager`, `PassInstrumentationAnalysis`, and preserved-analysis sets. Risks/study notes: proxy invalidation is subtle around deleted functions and deferred outer-analysis invalidations; `EagerlyInvalidate` changes per-function preservation semantics materially.
