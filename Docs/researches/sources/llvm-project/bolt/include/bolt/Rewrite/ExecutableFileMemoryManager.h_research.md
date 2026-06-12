# Research: sources/llvm-project/bolt/include/bolt/Rewrite/ExecutableFileMemoryManager.h

## Purpose

`ExecutableFileMemoryManager.h` declares BOLT's `jitlink::JITLinkMemoryManager` implementation. It allocates linked object sections into the executable-file model instead of ordinary JIT memory, updating `BinaryContext` section state as JITLink materializes BOLT-generated and user-supplied objects.

## Important APIs and Data Structures

- `ExecutableFileMemoryManager` derives from `jitlink::JITLinkMemoryManager`.
- `BinaryContext &BC` is the target section registry and layout owner.
- `NewSecPrefix` and `OrgSecPrefix` control naming for newly created and preserved original sections.
- `ObjectsLoaded` distinguishes the main object emitted by `RewriteInstance` from additional linked objects.
- `allocate()` and `deallocate()` implement the JITLink memory-manager interface.
- `updateSection()` is the private helper that writes allocated section content, size, and alignment back to BOLT section state.

## Control Flow

JITLink calls `allocate()` for a link graph. The manager maps graph sections to BOLT sections, updates contents and attributes, and completes allocation through the callback. After the main rewrite object is loaded, `ObjectsLoaded` allows subsequent objects to be handled as auxiliary link inputs rather than primary `BinaryContext` sections. `deallocate()` handles finalized allocation cleanup through JITLink's callback protocol.

## Dependencies

The header depends on JITLink memory-manager APIs, JITLink sections/link graphs, LLVM strings, `BinaryContext`, and standard integer/string types.

## Integration Points

`JITLinkLinker` owns this memory manager. `RewriteInstance` configures new/original section prefixes so linked sections map correctly into the output executable's BOLT section namespace.

## Risks

Incorrect section prefix handling can overwrite or confuse original and generated sections. Allocation semantics must satisfy JITLink callback expectations; failing to call callbacks correctly can hang or fail linking. Auxiliary objects should not be treated as primary rewrite sections after `ObjectsLoaded` changes.

## Test and Build Signals

Build signals include compiling against LLVM JITLink APIs. Behavioral signals include successful BOLT linking, correct output section contents and alignments, runtime-library objects loading after the main object, and stable deallocation with no stale section data.
