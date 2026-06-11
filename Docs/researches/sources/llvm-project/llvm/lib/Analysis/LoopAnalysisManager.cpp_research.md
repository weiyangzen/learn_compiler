# Research: sources/llvm-project/llvm/lib/Analysis/LoopAnalysisManager.cpp

Source group: `group-006256-4d32e8966c86`
Grouped report: `Docs/researches/groups/group-006256-4d32e8966c86_research.md`

## `sources/llvm-project/llvm/lib/Analysis/LoopAnalysisManager.cpp`
- Purpose: wires the new pass manager’s loop analysis cache to function-level invalidation and standard loop analysis dependencies.
- Important symbols: explicit template instantiations for `AnalysisManager<Loop, LoopStandardAnalysisResults &>` and its proxies; `LoopAnalysisManagerFunctionProxy::Result::invalidate`; `getLoopPassPreservedAnalyses`; `LoopAnalysisManagerFunctionProxy::run`.
- Dependencies: uses `LoopInfo` to enumerate loop keys, `FunctionAnalysisManager` invalidation, and standard analyses like AA, AssumptionCache, DominatorTree, ScalarEvolution, and optional `MemorySSA`.
- Integration role: if function-level state invalidates critical loop dependencies, it forcibly clears per-loop cached analysis results; otherwise it propagates refined `PreservedAnalyses` into each cached loop result in postorder. This is the bridge that keeps loop analysis caches coherent across function passes.
- Risks: invalidation correctness is the whole point here. The code deliberately nulls `InnerAM` after destructive invalidation, so misuse after invalidation would be dangerous. It also assumes loop objects remain valid as cache keys even if `LoopInfo` becomes stale.
- Study notes: compare the two paths in `invalidate`: full cache wipe on major invalidation versus selective inner invalidation with optional preserved-set adjustment from outer-analysis proxy mappings.
