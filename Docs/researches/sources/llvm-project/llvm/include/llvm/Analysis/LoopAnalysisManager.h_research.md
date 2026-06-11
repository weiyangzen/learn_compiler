# Research: sources/llvm-project/llvm/include/llvm/Analysis/LoopAnalysisManager.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/LoopAnalysisManager.h`
- Purpose: new-PM infrastructure for per-loop analyses and proxies between loop and function analysis managers.
- Important symbols: `LoopStandardAnalysisResults`, `LoopAnalysisManager`, `LoopAnalysisManagerFunctionProxy` and specialized `Result`, `FunctionAnalysisManagerLoopProxy`, `getLoopPassPreservedAnalyses`.
- Dependencies: pass-manager templates, core loop/function analyses, optional `MemorySSA`.
- Integration role: formalizes the standard analysis bundle loop passes may assume and defines invalidation/ownership mechanics between function-level and loop-level caches.
- Risks: proxy result owns cleanup responsibilities and must track `MemorySSA` usage via `markMSSAUsed`; invalidation bugs here would poison loop-analysis cache correctness across the pipeline.
- Study notes: this header is infrastructure, not an analysis itself. The specialized proxy `Result` is the important part because loops are nested IR units with function-owned storage.
