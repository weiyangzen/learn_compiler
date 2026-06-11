# Research: sources/llvm-project/llvm/lib/Analysis/CallGraphSCCPass.cpp

Source group: `group-006250-953ecb832da1`
Grouped report: `Docs/researches/groups/group-006250-953ecb832da1_research.md`

## `sources/llvm-project/llvm/lib/Analysis/CallGraphSCCPass.cpp`
- Purpose: legacy call-graph-SCC pass manager and pass base class for bottom-up SCC traversal over `CallGraph`.
- Important symbols/config:
  - CLI/config: `MaxDevirtIterations` and `MaxSCCIterations` statistic.
  - `CGPassManager`: legacy `ModulePass` + `PMDataManager` that runs `CallGraphSCCPass`es and nested `FPPassManager`s.
  - Core methods: `RunPassOnSCC`, `RefreshCallGraph`, `RunAllPassesOnSCC`, `runOnModule`.
  - `CallGraphSCC::{ReplaceNode, DeleteNode}` keep SCC iterator state coherent during graph mutation.
  - `CallGraphSCCPass::assignPassManager` and `getAnalysisUsage`.
  - `PrintCallGraphPass` and `DummyCGSCCPass`.
- Dependencies: legacy pass manager infrastructure, `CallGraph`, `AbstractCallSite`, timing/remarks/debug support.
- Integration role: older CGSCC execution model; refreshes the legacy call graph after function passes and supports repeated SCC processing when indirect calls become direct.
- Risks:
  - `RefreshCallGraph` is heuristic for detecting devirtualization after arbitrary function passes.
  - Mixed execution of function passes and SCC passes can leave the call graph stale until refresh.
  - Legacy infrastructure has more manual invalidation/update burden than the newer `LazyCallGraph` path.
- Study notes: compare this file with `CGSCCPassManager.cpp` to see the transition from legacy manual refresh to new incremental graph-update infrastructure.
