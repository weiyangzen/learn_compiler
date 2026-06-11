# Research: sources/llvm-project/llvm/lib/Support/BalancedPartitioning.cpp

Source group: `group-006385-95b9accc4521`
Grouped report: `Docs/researches/groups/group-006385-95b9accc4521_research.md`

## `sources/llvm-project/llvm/lib/Support/BalancedPartitioning.cpp`
- Purpose: implements recursive balanced graph partitioning over `BPFunctionNode` objects.
- Important symbols/config: `BalancedPartitioning::run`, `bisect`, `split`, `runIterations`, `runIteration`, `moveFunctionNode`, `moveGain`, `logCost`, `log2Cached`; internal `BPThreadPool` wraps `ThreadPool` plus active-thread tracking and a condition variable.
- Dependencies: `LLVM_ENABLE_THREADS` gates threaded execution; uses `DenseMap`, `stable_sort`, `partition`, `zip`, `format`, `formatv`, `ThreadPool`, and `std::mt19937`.
- Integration role: partitions function nodes into recursively assigned buckets, preserving original order only at leaf buckets.
- Risks: `runIterations` mutates `UtilityNodes` in-place by filtering and renumbering, so callers must treat the input graph as consumable. Threading depends on careful active-thread accounting; if task spawning logic changes, `wait()` semantics can deadlock.
- Study notes: initial split is deterministic by input order, refinement is deterministic per subtree because RNG is seeded from `RootBucket`. Gain caching lives in per-signature state and is invalidated only for moved utility nodes.
