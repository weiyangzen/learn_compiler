# Research: sources/llvm-project/llvm/include/llvm/IR/PredIteratorCache.h

Source group: `group-006217-cf55b0af0d9f`
Grouped report: `Docs/researches/groups/group-006217-cf55b0af0d9f_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/PredIteratorCache.h`

Purpose: tiny caching wrapper for repeated predecessor-list queries on `BasicBlock`s.

Important symbols/configuration:
- `PredIteratorCache::get(BasicBlock *BB)` memoizes `predecessors(BB)` into an `ArrayRef<BasicBlock *>`.
- Storage uses `DenseMap<BasicBlock *, ArrayRef<BasicBlock *>>` plus a `BumpPtrAllocator`.
- `size(BB)` is a thin wrapper over `get(BB).size()`.
- `clear()` invalidates all cached arrays and resets allocator state.

Dependencies:
- CFG utilities via `llvm/IR/CFG.h`.
- `SmallVector`, `ArrayRef`, `DenseMap`, `BumpPtrAllocator`.

Integration role:
- Useful in analyses/transforms that repeatedly ask for predecessors of the same blocks and want to avoid re-walking CFG links.

Risks:
- Cache is purely structural and has no CFG invalidation tracking. Any CFG mutation after caching makes entries stale until `clear()` is called.
- Returned `ArrayRef` points into allocator-owned memory; it is only valid until `clear()` or destruction.

Study notes:
- This is intentionally minimal: no selective invalidation, no reverse mapping, no thread-safety.
- The design trades accuracy after CFG edits for very cheap repeated lookups in read-mostly passes.
