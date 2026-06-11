# Research: sources/llvm-project/llvm/include/llvm/IR/LegacyPassManagers.h

Source group: `group-006215-ed410e17fc55`
Grouped report: `Docs/researches/groups/group-006215-ed410e17fc55_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/LegacyPassManagers.h`
- Purpose: Internal declaration hub for the legacy pass manager infrastructure: scheduling, analysis availability, invalidation, nesting, and debug reporting.
- Important symbols/configuration:
  - File-level overview documents the hierarchy: `PMTopLevelManager`, `PMDataManager`, `PassManagerImpl`, `FunctionPassManagerImpl`, `MPPassManager`, `FPPassManager`, etc.
  - `PassManagerPrettyStackEntry` emits pass/value/module context in crash stack traces.
  - `PMStack` tracks active pass managers during recursive assignment/scheduling.
  - `PMTopLevelManager` owns manager collections, immutable passes, “last user” maps for analysis lifetime, memoized `AnalysisUsage`, and pass registry lookup caching.
  - `PMDataManager` tracks `AvailableAnalysis`, inherited analysis from active stacks, pass vectors, removal of dead/unpreserved analysis, and size-remark emission.
  - `FPPassManager` batches function passes/basic-block managers and runs them function-by-function while presenting as a `ModulePass`.
- Dependencies: ADT containers, `llvm/Pass.h`, `PrettyStackTrace`, `Module`, `Function`, `Value`, pass registry types.
- Integration role: Implements the old PM’s core semantics: ensure required analyses exist, reuse/purge them correctly, and preserve pass execution ordering across nesting levels.
- Risks:
  - Complex coupled state: `LastUser` and `InversedLastUser` must remain synchronized.
  - Memoization and uniqueing are partly performance hacks; comments note pass registry queries are “slow or racy.”
  - Multiple inheritance and manager nesting raise maintenance cost and make invalidation bugs subtle.
- Study notes: Focus first on `PMTopLevelManager::schedulePass`, `PMDataManager::{recordAvailableAnalysis, removeNotPreservedAnalysis, initializeAnalysisImpl}`, then on concrete managers.
