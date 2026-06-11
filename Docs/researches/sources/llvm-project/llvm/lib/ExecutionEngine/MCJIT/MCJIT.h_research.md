# Research: sources/llvm-project/llvm/lib/ExecutionEngine/MCJIT/MCJIT.h

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/MCJIT/MCJIT.h`
Declares `MCJIT`, its helper `LinkingSymbolResolver`, and the internal `OwningModuleContainer` that tracks modules across added/loaded/finalized states. Important APIs are module/object/archive addition, `generateCodeForModule`, finalization methods, lookup methods, listener registration, and symbol-address accessors; important members include `TM`, `MemMgr`, `Resolver`, `Dyld`, `OwnedModules`, `Archives`, `Buffers`, and `LoadedObjects`. Dependencies are `ExecutionEngine.h`, `RTDyldMemoryManager.h`, and `RuntimeDyld.h`. Risks/study notes: module lifetime is managed manually with raw pointers in `SmallPtrSet`, so invariants depend on correct state transitions and destructor cleanup.
