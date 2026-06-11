# Research: sources/llvm-project/llvm/include/llvm/ADT/DenseMap.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/DenseMap.h`
Purpose: LLVM’s core open-addressed hash map with tombstones, customizable key traits, inline-small variant, epoch-checked iterators, and heterogeneous lookup support. Key structures are `DenseMapBase`, `DenseMap`, `SmallDenseMap`, `DenseMapIterator`, quadratic probing in `LookupBucketFor/doFind`, growth/shrink heuristics, tombstone management, `try_emplace`/`insert_as`, and iterator invalidation via `DebugEpochBase`; it depends on `DenseMapInfo`, `EpochTracker`, memory allocation helpers, math/power-of-two helpers, and reverse-iteration traits, and is a foundational dependency for many other LLVM ADTs. Risks/study notes: correctness relies on valid `EmptyKey`/`TombstoneKey` sentinels, iterators are fail-fast only with ABI-breaking checks, `erase` destroys only mapped values and leaves tombstone keys, and moved-from `SmallDenseMap` uses a “zombie” internal state that is valid only for destruction/reassignment.
