# Research: sources/llvm-project/llvm/include/llvm/Support/Recycler.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Recycler.h`
- Purpose: freelist-based object recycler that reuses deallocated storage rather than returning it immediately to the underlying allocator.
- Key symbols: template `Recycler<T, Size, Align>`, internal `FreeNode`, `Allocate`, `Deallocate`, `clear`, `PrintStats`, and exported `PrintRecyclerStats`.
- Dependencies/integration/risk: depends on `Allocator.h`, sanitizer hooks, and type traits; supports special handling for `BumpPtrAllocator` because its `Deallocate` is a no-op. Risks: destructor asserts the recycler is empty unless `clear()` was called, and lifetime/destructor management of the recycled objects remains the caller’s responsibility.
