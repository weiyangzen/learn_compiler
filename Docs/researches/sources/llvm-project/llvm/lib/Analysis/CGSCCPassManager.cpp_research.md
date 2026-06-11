# Research: sources/llvm-project/llvm/lib/Analysis/CGSCCPassManager.cpp

Source group: `group-006250-953ecb832da1`
Grouped report: `Docs/researches/groups/group-006250-953ecb832da1_research.md`

## `sources/llvm-project/llvm/lib/Analysis/CGSCCPassManager.cpp`
- Purpose: new-pass-manager infrastructure for running analyses/transforms over `LazyCallGraph::SCC` and `RefSCC` structures while tracking graph mutation, SCC refinement, merging, and cross-manager invalidation.
- Important symbols/config:
  - CLI flag: `abort-on-max-devirt-iterations-reached`.
  - Template specialization: `PassManager<LazyCallGraph::SCC,...>::run`.
  - `ModuleToPostOrderCGSCCPassAdaptor::run`: top-level module-to-CGSCC traversal with `RCWorklist`, `CWorklist`, `InvalidSCCSet`, `CGSCCUpdateResult`.
  - `DevirtSCCRepeatedPass`: repeats a pass while indirect calls become direct.
  - `CGSCCToFunctionPassAdaptor`: runs function passes over functions within an SCC and updates the call graph if needed.
  - Proxy/invalidation machinery:
    - `CGSCCAnalysisManagerModuleProxy`
    - `FunctionAnalysisManagerCGSCCProxy`
    - `updateNewSCCFunctionAnalyses`
  - Graph update helpers:
    - `incorporateNewSCCRange`
    - `updateCGAndAnalysisManagerForPass`
    - exported wrappers `updateCGAndAnalysisManagerForFunctionPass` / `...ForCGSCCPass`.
- Dependencies: `LazyCallGraph`, all pass manager/proxy abstractions, preserved-analysis sets, instrumentation, IR instruction scanning, value handles.
- Integration role: backbone of the modern CGSCC pipeline; ensures transforms that mutate calls/ref edges preserve coherent SCC traversal and analysis caches.
- Risks:
  - Correctness depends on precise updates to `CGSCCUpdateResult`, invalidated SCC sets, and proxies.
  - Function passes are not allowed to introduce arbitrary new call/ref edges; assertions enforce this model.
  - SCC merge/split ordering is subtle; worklist reinsertion is necessary to avoid stale postorder assumptions.
- Study notes: two key flows to understand are `ModuleToPostOrderCGSCCPassAdaptor::run()` for traversal and `updateCGAndAnalysisManagerForPass()` for graph mutation bookkeeping.
