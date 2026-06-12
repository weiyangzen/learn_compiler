# Research: sources/llvm-project/bolt/include/bolt/Core/BinarySection.h

## Purpose
`BinarySection` represents a section in an input or output binary. It stores section identity, flags, contents, relocations, pending patches, output placement, finalization state, and helpers for emitting, writing, reordering, and hashing section data.

## Important APIs/Data Structures
The class stores immutable input metadata such as name, `SectionRef`, contents, address, size, input file offset, alignment, ELF type/flags, and RELRO state. It maintains `RelocationSetType` sets for regular and dynamic relocations, a pending relocation vector, binary patches, and an optional `BinaryPatcher`. Output fields include output name/address/size/file offset/contents, section ID, output index, reorder/anonymous/link-only flags, and creation order.

Key APIs include constructors for input/copy/synthetic sections, property predicates (`isText`, `isData`, `isBSS`, `isAllocatable`, etc.), relocation management, patcher registration, output state setters, `emitAsData`, `write`, `flushPendingRelocations`, `updateContents`, `reorderContents`, `hash`, `print`, and `encodeELFNote`.

## Control Flow
`BinaryContext` registers sections from input `SectionRef`s or synthetic data. Analyses query section properties and contents, add relocations or patches, and may reorder section contents according to `BinaryData` order. During output, sections are finalized with output address/file-offset/content state, emitted or written, and pending relocations are flushed through a symbol resolver.

## Dependencies
The header depends on BOLT `DebugData` and `Relocation`, LLVM ELF/MachO/object file APIs, `ArrayRef`, raw streams, and standard `map`, `memory`, and `set`. It forward-declares `MCStreamer`, `MCSymbol`, `BinaryContext`, and `BinaryData`.

## Integration Points
`BinaryContext` is the owner/registrar and friend. `BinaryData` objects refer back to sections and can be used to reorder contents or compute hashes. Emission uses `MCStreamer`; relocation flushing uses output symbol resolution. ELF note helpers define BOLT note types for BAT and instrumentation tables.

## Risks
Input and output contents have different ownership rules. `updateContents` deletes old output data only when the section does not have a memory-manager section ID and is not pointing at original input contents. Relocation offsets are section-relative and asserted within input size. Duplicate section names and zero-size sections require careful lookup and containment handling.

## Test/Build Signals
Validation should cover section property classification, duplicate-name lookup through `BinaryContext`, relocation add/remove/take behavior, pending relocation flushing, content updating ownership, output padding/write size, ELF note encoding, and content reordering. Build signal includes successful compilation against ELF and MachO object APIs.
