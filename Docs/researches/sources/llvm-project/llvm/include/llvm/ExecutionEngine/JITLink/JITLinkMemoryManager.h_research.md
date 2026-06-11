# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/JITLinkMemoryManager.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/JITLinkMemoryManager.h`
- Purpose: abstract memory-allocation/finalization API for JITLink plus helper implementations. Important symbols are `JITLinkMemoryManager`, `FinalizedAlloc`, `InFlightAlloc`, `BasicLayout`, `SimpleSegmentAlloc`, and `InProcessMemoryManager`.
- Dependencies / integration: connects `LinkGraph` section/group layout to executor memory, working memory, finalization callbacks, and deallocation actions; `BasicLayout` groups by memory protection/lifetime, while `InProcessMemoryManager` provides a concrete host-process allocator. Risks and study notes: async lifecycle is central, `FinalizedAlloc` must be explicitly deallocated, working-memory / executor-memory duality is easy to get wrong, and thread safety is required of implementations.
