# Research: sources/llvm-project/llvm/include/llvm/ADT/ImmutableList.h

Source group: `group-006152-bd503d49b334`
Grouped report: `Docs/researches/groups/group-006152-bd503d49b334_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/ImmutableList.h`
- Purpose: persistent functional list with structural uniquing through a factory-managed `FoldingSet`.
- Important symbols: `ImmutableListImpl<T>` holds `Head` and `Tail`; `ImmutableList<T>` is the value-semantic wrapper with iterators and O(1) identity equality; `ImmutableListFactory<T>` owns allocation and uniquing, with `concat`, `add`, `emplace`, and `create`.
- Dependencies: `FoldingSet`, `BumpPtrAllocator`, and `DenseMapInfo`; `T` must be trivially destructible and profile-able with `FoldingSetNodeID::Add`.
- Integration role: provides cheap persistent list snapshots for analyses or symbolic data structures where sharing tails matters more than mutation.
- Risks: equality is only meaningfully O(1) because lists from one factory are uniqued; comparing across factories is warned against; allocator ownership is packed into a tagged `uintptr_t`, so lifetime discipline matters.
- Study notes: the API is intentionally pointer-like; most cost is shifted into factory lifetime and uniquing, not per-list destruction.
