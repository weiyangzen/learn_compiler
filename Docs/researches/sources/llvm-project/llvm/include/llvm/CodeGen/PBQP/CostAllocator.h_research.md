# Research: sources/llvm-project/llvm/include/llvm/CodeGen/PBQP/CostAllocator.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/PBQP/CostAllocator.h`
- Purpose: pooling/uniquing allocator for PBQP cost vectors and matrices using shared ownership.
- Important symbols: generic `ValuePool<ValueT>`; internal `PoolEntry` with `shared_from_this`; `PoolCostAllocator<VectorT, MatrixT>` yielding `VectorPtr`/`MatrixPtr`.
- Dependencies: `DenseSet`, `shared_ptr`, `hash_value` and equality on pooled value types.
- Integration role: reduces memory blowup in large PBQP graphs by deduplicating identical cost objects.
- Risks: value types must have correct hashing/equality; pool entry lifetime is tied to shared_ptr aliasing and destructor-based removal.
- Study notes: `PoolRef` aliases the internal entry but points at the contained `ValueT`, which is the key ownership trick here.
