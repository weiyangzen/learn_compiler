# Research: sources/llvm-project/lld/MachO/Target.h

## Purpose
Defines the architecture abstraction used by the Mach-O linker for relocation decoding, instruction patching, stubs, Objective-C message-send stubs, thunks, page size, and compact-unwind mode encodings.

## Important APIs/Data Structures
`TargetInfo` is the central virtual interface. It exposes `getEmbeddedAddend`, `relocateOne`, stub/helper writers, Objective-C stub generation, optional ICF-safe thunk support, `relaxGotLoad`, `populateThunk`, relocation attribute lookup, and dtrace relocation handling. `LP64` and `ILP32` define Mach-O layout types, header magic, load-command kinds, page-zero size, and word size.

## Control Flow
Concrete target factories such as `createX86_64TargetInfo`, `createARM64TargetInfo`, and `createARM64_32TargetInfo` instantiate subclasses. Writer and scanner code use the initialized global `target` to decide how to process each relocation and how much space to allocate for architecture-specific stubs.

## Dependencies
Depends on Mach-O structs, relocation metadata, LLVM Mach-O constants, math helpers, memory buffers, and compact unwind encodings.

## Integration Points
Integrated by `SyntheticSections.h`, `Writer.cpp`, unwind generation, input-section relocation application, and architecture-specific Mach-O source files.

## Risks
Incorrect relocation attributes or stub sizes cascade into bad binding, branch-range handling, or corrupt instruction encodings. The LP64/ILP32 layout templates must match actual Mach-O ABI structs.

## Test/Build Signals
Compilation checks virtual API consistency. Mach-O architecture lit tests for relocations, stubs, thunks, compact unwind, page-zero, and chained fixups provide behavioral signals.
