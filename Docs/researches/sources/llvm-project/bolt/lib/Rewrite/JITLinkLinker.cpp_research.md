# Research: sources/llvm-project/bolt/lib/Rewrite/JITLinkLinker.cpp

## Purpose

`JITLinkLinker.cpp` implements BOLT's `BOLTLinker` path using LLVM JITLink. It turns object buffers emitted by BOLT or runtime libraries into linked sections, resolves external references through `BinaryContext`, preserves otherwise-prunable sections, maps linked sections to final output addresses, and records linked symbol addresses.

## Important APIs and Data Structures

- `hasSymbols()` checks whether a JITLink block already owns any symbols.
- `markSectionsLive()` adds anonymous live symbols to allocatable symbol-less blocks and then marks all symbols live.
- `reassignSectionAddress()` assigns JITLink block addresses from a mapped `BinarySection` output address.
- `JITLinkLinker::Context : jitlink::JITLinkContext` supplies memory management, pass configuration, lookup, resolution, and finalization callbacks.
- `JITLinkLinker::loadObject()` creates a `LinkGraph` from an object buffer and invokes `jitlink::link()`.
- `lookupSymbolInfo()` returns symbol address and size from the linker's `Symtab`.
- `orderedBlocks()` sorts section blocks by address.
- `sectionSize()` computes aligned aggregate size for a JITLink section.

## Control Flow

`loadObject()` creates a JITLink graph, validates that the object's architecture matches `BC.TheTriple`, constructs a context, and starts linking. The context disables default target passes because those can modify DWARF in ways incompatible with BOLT.

During pass configuration, `markSectionsLive()` is added before pruning, section-address reassignment is added after allocation, and RISC-V relaxation is added for RISC-V targets. Symbol lookup first checks symbols produced by previous linked objects, then `BinaryData` by name, then GOT symbols, and finally resolves unknown names to address zero. When symbols are resolved, defined symbols are copied into `Symtab`; when finalized, allocation handles are retained and `ObjectsLoaded` is incremented in the memory manager.

## Dependencies

The file depends on JITLink core APIs, RISC-V ELF relaxation, ORC executor address and symbol definitions, BOLT `BinaryContext`, `BinaryData`, `BinarySection`, and `ExecutableFileMemoryManager`. It also uses LLVM debug logging and the BOLT symbol string pool.

## Integration Points

`MachORewriteInstance` and other rewrite paths use `JITLinkLinker` to link emitted object code back into the binary image. `ExecutableFileMemoryManager` owns section buffer allocation and registration, while the `SectionsMapper` callback provided to `loadObject()` maps BOLT sections to final addresses. Runtime library linking can reuse the same symbol table and object-load count.

## Risks

Unknown symbols resolve to zero rather than producing an immediate error, so tests need to catch accidental unresolved references. `reassignSectionAddress()` deliberately does not realign block addresses to preserve non-relocation-mode assumptions, which is sensitive to block ordering and original function addresses. Default target passes are disabled to protect DWARF, so any future dependency on those passes must be added explicitly. The destructor assumes all retained allocations can be deallocated successfully with `cantFail`.

## Test and Build Signals

Tests should cover linking multiple objects, cross-object symbol lookup, `BinaryData` and GOT symbol resolution, section liveness for symbol-less blocks, architecture mismatch failure, and RISC-V relaxation configuration. Runtime signals include `BOLT-ERROR: JITLink failed` on link errors and debug traces for symbol lookup resolution.
