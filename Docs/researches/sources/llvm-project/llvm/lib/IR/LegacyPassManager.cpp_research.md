# Research: sources/llvm-project/llvm/lib/IR/LegacyPassManager.cpp

Source group: `group-006351-1889786be23d`
Grouped report: `Docs/researches/groups/group-006351-1889786be23d_research.md`

## `sources/llvm-project/llvm/lib/IR/LegacyPassManager.cpp`
- Purpose: full implementation of LLVM’s legacy pass manager stack, including module/function managers, analysis scheduling, invalidation, debug tracing, and “on-the-fly” lower-level analyses.
- Important symbols: `PassDebugging` CLI option controls tracing; `PMTopLevelManager` owns scheduling and last-user tracking; `PMDataManager` manages available/preserved analyses and pass freeing; `FunctionPassManagerImpl`, `FPPassManager`, `MPPassManager`, and `PassManagerImpl` run passes at different scopes; `emitInstrCountChangedRemark()` emits `size-info` diagnostics when enabled.
- Dependencies/configuration: uses pass registry metadata (`PassInfo`), `AnalysisUsage`, `AnalysisResolver`, time profiling, pretty-stack integration, and `LLVMContext::yield()` for cooperative interruption points.
- Integration role: the legacy optimization pipeline runtime; it resolves dependencies, injects printer passes, materializes function analyses on demand for module passes, and owns pass object lifetimes.
- Risks: scheduling/invalidation logic is complex and heavily assertion-driven; correctness depends on passes accurately declaring required/preserved analyses and change flags; missing registry entries or depth mismatches become fatal.
- Study notes: study the hierarchy in order: `PMTopLevelManager::schedulePass` -> `PMDataManager::add/removeNotPreservedAnalysis` -> `FPPassManager::runOnFunction` / `MPPassManager::runOnModule`; the “on-the-fly” analysis path is in `MPPassManager::addLowerLevelRequiredPass/getOnTheFlyPass`.
