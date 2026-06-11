# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/SSAUpdaterBulk.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/SSAUpdaterBulk.h`
Purpose: batched SSA rewrite helper that amortizes work across many variables/uses before a single `RewriteAllUses` pass. Important symbols: `SSAUpdaterBulk`, its per-variable bookkeeping (`AddVariable`, `AddAvailableValue`, `AddUse`), rewriting entry points, and test-visible `EliminateNewDuplicatePHINodes`. Dependencies include `PredIteratorCache`, `DominatorTree`, `PHINode`, `Use`, `Value`, and `BasicBlock`. Risk/study note: unlike `SSAUpdater`, updates are deferred, so correctness depends on fully populating the bookkeeping before rewriting.
