# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/ELFDebugObjectPlugin.cpp

Source group: `group-006334-c5c339a9c33f`
Grouped report: `Docs/researches/groups/group-006334-c5c339a9c33f_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/ELFDebugObjectPlugin.cpp`
- Purpose: Preserves original ELF object bytes, patches section load addresses after layout, copies the debug object into target memory, and registers it for debugger consumption.
- Important symbols/configuration: `DebugObject` owns staging memory, finalized allocation lifetime, and async communication of target ranges; `notifyMaterializing` copies the raw input ELF object into a read-only `SimpleSegmentAlloc`; `modifyPassConfig` adds a post-allocation pass to patch section headers and finalize the copied object, then a post-fixup pass to move the object under a resource key and queue a registration alloc action.
- Dependencies: `JITLinkMemoryManager`, `SimpleSegmentAlloc`, ELF parsing helpers, `ExecutionSession`, wrapper calls to the bootstrap symbol `rt::RegisterJITLoaderGDBAllocActionName`.
- Integration role: ELF counterpart to MachO debugger support, but implemented by retaining a near-original ELF object instead of synthesizing a new container inside the graph.
- Risks: Contains a FIXME about allocating a separate debug object instead of a graph section; asynchronous finalize/report flow is subtle; section-address patching only updates sections that still exist by name after linking; deregistration is not implemented.
- Study notes: The visible comment’s five-step workflow is accurate and worth following. This file is also a good example of using plugin pass phases plus `notifyFailed`/resource-key hooks to manage auxiliary allocations safely.
