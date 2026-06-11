# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/RuntimeDyld.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/RuntimeDyld.h`
- Purpose: main public API for LLVM’s runtime dynamic linker used by MCJIT and some ORC paths.
- Error model: `RuntimeDyldError` is a dedicated `ErrorInfo` subclass for linker-originated failures.
- Major nested types: `LoadedObjectInfo` exposes section-ID/load-address mapping and debug-object access; `MemoryManager` defines allocation, EH-frame registration, finalization, optional reservation, TLS allocation, and post-load notification hooks.
- Main operations: `loadObject`, `resolveRelocations`, `mapSectionAddress`, `registerEHFrames`, `finalizeWithMemoryManagerLocking`, symbol lookups (`getSymbolLocalAddress`, `getSymbolSectionID`, `getSymbol`, `getSymbolTable`), section inspection (`getSectionContent`, `getSectionLoadAddress`).
- Integration role: `RuntimeDyld` owns a `RuntimeDyldImpl` pimpl and delegates allocation to a user-supplied `MemoryManager` plus symbol resolution to `JITSymbolResolver`.
- ORC bridge: experimental `jitLinkForORC` asynchronously constructs/uses a `RuntimeDyld` via CPS callbacks `OnLoaded` and `OnEmitted`.
- Dependencies: object-file APIs, debug info context, `JITSymbol`, `Error`, `FunctionExtras`, `LoadedObjectInfo`.
- Risks/study notes: `setProcessAllSections` must be called before any load; `MemoryManager::FinalizationLocked` and `finalizeWithMemoryManagerLocking` are specifically about recursive finalization across shared memory managers; target vs local section addresses are distinct and remapping-aware.
