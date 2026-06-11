# Research: sources/llvm-project/llvm/include/llvm/ADT/ImmutableSet.h

Source group: `group-006152-bd503d49b334`
Grouped report: `Docs/researches/groups/group-006152-bd503d49b334_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/ImmutableSet.h`
- Purpose: core implementation of immutable AVL trees plus persistent set wrappers built on them.
- Important symbols: `ImutAVLTree` stores left/right children, intrusive refcount, cached digest, mutability/canonicalization flags, and value payload; `ImutAVLFactory` performs structural edits (`add`, `remove`, balancing, canonicalization, node recycling); iterators include generic and in-order traversal wrappers; traits `ImutProfileInfo`/`ImutContainerInfo` define profiling and comparison; `ImmutableSet` and `ImmutableSetRef` are the public containers.
- Dependencies: `DenseMap`, `FoldingSet`, `IntrusiveRefCntPtr`, `SmallVector`, `BumpPtrAllocator`, debug/error helpers. Canonicalization uses digest bucketing plus structural comparison.
- Integration role: this is the shared persistent-tree substrate used directly for sets and indirectly for maps; it offers cheap snapshotting, structural sharing, and optional canonical deduplication.
- Risks: the implementation mixes “mutable until escaped” nodes with immutable published nodes, so factory discipline is critical; digest collisions are resolved structurally but still add cost; manual `retain`/`release` paths and free-node recycling increase footgun potential if misused.
- Study notes: read `ImutAVLFactory::balanceTree`, `add_internal`, `remove_internal`, and `getCanonicalTree` to understand behavior; the public `ImmutableSet` API is small because almost all policy lives in traits/factory logic.
