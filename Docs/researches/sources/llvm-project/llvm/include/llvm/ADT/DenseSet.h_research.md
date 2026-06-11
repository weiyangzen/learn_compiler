# Research: sources/llvm-project/llvm/include/llvm/ADT/DenseSet.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/DenseSet.h`
Purpose: set wrapper built on `DenseMap`/`SmallDenseMap` using empty-value buckets to store keys only. Core pieces are `detail::DenseSetPair`, `DenseSetImpl`, iterator adapters over map iterators, `insert/find/find_as/contains/erase`, and public aliases `DenseSet` and `SmallDenseSet`; it integrates as the canonical dense hash set and depends mainly on `DenseMap`, `DenseMapInfo`, and range/iterator helpers. Risks/study notes: behavior inherits DenseMap’s sentinel-key and invalidation constraints, `resize()` delegates to `TheMap.resize(Size)` in visible code even though that API is not shown in `DenseMapBase` here, and heterogeneous lookup correctness depends entirely on matching `DenseMapInfo` overloads.
