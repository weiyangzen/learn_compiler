# Research: sources/llvm-project/llvm/include/llvm/ADT/ImmutableMap.h

Source group: `group-006152-bd503d49b334`
Grouped report: `Docs/researches/groups/group-006152-bd503d49b334_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/ImmutableMap.h`
- Purpose: persistent map wrapper built on the immutable AVL tree infrastructure from `ImmutableSet.h`.
- Important symbols: `ImutKeyValueInfo` defines key/data extraction and profiling for `pair<Key,Val>`; `ImmutableMap` stores an intrusive refcounted tree root and exposes `Factory::add/remove`, `contains`, `lookup`, iterators, `getMaxElement`, and structural equality; `ImmutableMapRef` is a factory-bound lightweight variant.
- Dependencies: directly depends on `ImmutableSet.h` for `ImutAVLTree`, iterators, traits, and canonicalization support; also uses `FoldingSet` and allocator infrastructure.
- Integration role: supplies persistent associative maps for clients needing versioned snapshots without destructive updates; canonicalization can deduplicate structurally equal trees.
- Risks: `lookup` returns raw pointers into tree storage; manual retain/release helpers expose lifetime details; behavior/performance depends on whether `Factory` canonicalization is enabled.
- Study notes: most real complexity lives in the shared AVL tree implementation, so this file is best viewed as an adapter from tree primitives to map semantics.
