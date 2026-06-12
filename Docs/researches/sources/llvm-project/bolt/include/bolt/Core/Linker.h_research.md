# Research: sources/llvm-project/bolt/include/bolt/Core/Linker.h

## Purpose
`Linker.h` declares the abstract `BOLTLinker` interface used by BOLT to load and link object buffers while allowing BOLT-controlled section address mapping and symbol lookup.

## Important APIs and Data Structures
`BOLTLinker` defines `SectionMapper`, `SectionsMapper`, and `SymbolInfo`. `loadObject` accepts a `MemoryBufferRef` and a callback that lets the caller remap section addresses before linking. `lookupSymbolInfo` returns an address and size for a named symbol or `std::nullopt` if absent.

## Control Flow
A concrete linker implementation receives an object buffer, invokes the section-mapping callback with a mapper function, applies any requested section address changes, then links the object. Later, BOLT asks for symbol addresses and sizes by name.

## Dependencies
The header depends only on LLVM `StringRef`, `MemoryBufferRef`, and small standard library types. `BinarySection` is forward-declared to avoid coupling the interface to full binary-section definitions.

## Integration Points
This is the seam between BOLT and linker implementations used for generated code or runtime support objects. It integrates with section layout, symbol resolution, and final binary emission code that needs linked helper symbols.

## Risks
Because this is an abstract interface, semantic mismatches in concrete implementations are the main risk. Section mapping must happen before linking and must use addresses compatible with BOLT's layout decisions. `lookupSymbolInfo` returning stale or size-less information can break emitted references.

## Test and Build Signals
Signals include tests that link instrumentation/runtime objects, verify section remapping, and look up helper symbols. Build risks are low because the interface is small, but any signature change affects all linker backends.
