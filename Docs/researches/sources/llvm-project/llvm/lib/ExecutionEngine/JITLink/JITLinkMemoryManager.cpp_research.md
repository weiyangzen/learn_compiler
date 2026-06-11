# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/JITLinkMemoryManager.cpp

Source group: `group-006332-235fce3fb8b3`
Grouped report: `Docs/researches/groups/group-006332-235fce3fb8b3_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/JITLinkMemoryManager.cpp`
- Purpose: memory layout/allocation implementation for JITLink, including graph-to-segment packing, in-process mapped-memory allocation, and a helper allocator for synthetic segment sets.
- Important symbols/config: `BasicLayout` groups blocks by `(MemProt, MemLifetime)`, computes content/zero-fill sizes and alignments, and assigns addresses/working memory in `apply()`. `InProcessMemoryManager` allocates two slabs (standard/finalize), applies page protections on finalize, and tracks deallocation actions.
- Dependencies: `JITLinkMemoryManager.h`, `JITLink.h`, `llvm::sys::Memory`, `orc::AllocActions`, `orc::shared::WrapperFunctionCall`.
- Integration role: used by `JITLinkerBase::linkPhase1/3/4` through the context’s memory manager. It is the bridge from logical `LinkGraph` layout to actual executable memory plus finalization/deallocation callbacks.
- Risks: layout fails if any segment alignment exceeds page size; total requested size must fit `size_t`; standard and finalize segments are allocated as one slab, which the FIXME notes can fragment memory; executable mappings rely on explicit instruction cache invalidation.
- Study notes: `NoAlloc` sections never enter this allocator path. `SimpleSegmentAlloc` is a utility for creating isolated segment layouts by building a temporary `LinkGraph`.
