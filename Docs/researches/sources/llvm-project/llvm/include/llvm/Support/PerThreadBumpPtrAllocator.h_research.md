# Research: sources/llvm-project/llvm/include/llvm/Support/PerThreadBumpPtrAllocator.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/PerThreadBumpPtrAllocator.h`
- Purpose: wraps an allocator type with one allocator instance per executor thread, allowing thread-local allocation without requiring the wrapped allocator to be thread-safe.
- Key symbols: template `parallel::PerThreadAllocator<AllocatorTy>`, methods `Allocate`, `Deallocate`, `getThreadLocalAllocator`, `Reset`, `getTotalMemory`, `getBytesAllocated`, and alias `PerThreadBumpPtrAllocator`.
- Dependencies/integration/risk: built on `Allocator.h` and `Parallel.h`; sizing uses `parallel::getThreadCount()` at construction and thread lookup uses `getThreadIndex()`. Risk: only safe on main thread or threads created by LLVM’s thread-pool executor; creating it before thread-pool strategy is initialized can mismatch allocator count to actual execution context.
