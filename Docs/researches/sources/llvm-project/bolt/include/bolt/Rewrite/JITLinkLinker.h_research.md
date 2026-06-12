# Research: sources/llvm-project/bolt/include/bolt/Rewrite/JITLinkLinker.h

## Purpose

`JITLinkLinker.h` declares BOLT's linker implementation backed by LLVM JITLink. It links BOLT-emitted object code and auxiliary objects into the binary rewrite model while exposing symbol lookup and section-size helpers.

## Important APIs and Data Structures

- `JITLinkLinker` derives from `BOLTLinker`.
- It owns a `BinaryContext &BC`, an `ExecutableFileMemoryManager`, a `jitlink::JITLinkDylib`, finalized allocations, and a `StringMap<SymbolInfo>` symbol table.
- `loadObject(MemoryBufferRef Obj, SectionsMapper MapSections)` links an object and maps its sections.
- `lookupSymbolInfo(StringRef Name)` returns linked symbol metadata.
- `orderedBlocks()` and `sectionSize()` inspect JITLink sections deterministically.
- The private `Context` helper is a friend and likely carries link-session callbacks/state in the implementation.

## Control Flow

Clients construct the linker with a binary context and executable-file memory manager, then call `loadObject()` for the main emitted object and any runtime or user objects. JITLink resolves symbols through the dylib and memory manager. After finalization, symbol information is recorded in `Symtab` for later output-value updates.

## Dependencies

The header depends on `bolt/Core/Linker.h`, `ExecutableFileMemoryManager`, JITLink dylib/block/section types, LLVM ADT containers, and standard ownership containers.

## Integration Points

`RewriteInstance::emitAndLink()` uses this linker to convert emitted object sections into final binary addresses. Runtime-library classes also link static library objects through the same `BOLTLinker` interface.

## Risks

Symbol table contents must match the finalized JITLink graph or later relocation/output address updates will be wrong. Section block ordering affects computed section sizes and emitted layout. The memory manager and linker share ownership-sensitive finalized allocation state.

## Test and Build Signals

Build signals include successful compilation against JITLink. Behavioral signals include linked BOLT output with resolved symbols, correct section sizes for multi-block sections, runtime-library object linking, and successful symbol lookup during output-value patching.
