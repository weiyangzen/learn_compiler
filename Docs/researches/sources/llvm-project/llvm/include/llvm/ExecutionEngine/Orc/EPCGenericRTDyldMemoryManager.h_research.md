# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCGenericRTDyldMemoryManager.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCGenericRTDyldMemoryManager.h`
- Purpose: `RuntimeDyld::MemoryManager` that allocates/finalizes sections in a remote executor using ORC runtime bootstrap functions, bridging older `RuntimeDyld`-based flows into EPC.
- Important symbols: `SymbolAddrs { Instance, Reserve, Initialize, Release, RegisterEHFrame, DeregisterEHFrame }`, allocation overrides, EH-frame registration hooks, `notifyObjectLoaded`, `finalizeMemory`, plus internal `SectionAlloc` / `SectionAllocGroup`.
- Dependencies / integration: depends on `ExecutorProcessControl`, `RuntimeDyld`, remote address types, and bootstrap symbols. It groups code/RO/RW allocations together so they can be reserved, initialized, and later released coherently.
- Risks / study notes: mutable shared state (`Unmapped`, `Unfinalized`, `FinalizedAllocs`, `ErrMsg`) is protected by a mutex, so ordering matters. EH-frame handling and remote address mapping are the obvious ABI-sensitive areas to inspect in the `.cpp`.
