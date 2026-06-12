# Research: sources/llvm-project/lld/wasm/Relocations.h

## Purpose
`Relocations.h` declares the relocation scanning phase for wasm input chunks. The phase validates relocation use and prepares output-side structures before relocation application writes final values.

## Important APIs/Data Structures
The only API is `void scanRelocations(InputChunk *chunk)`. `InputChunk` is forward-declared; concrete relocation records and symbol interactions are hidden in the implementation.

## Control Flow
Writer/layout code calls `scanRelocations()` for live chunks after liveness and before final serialization. The implementation updates type maps, GOT entries, function table entries, and undefined-symbol diagnostics.

## Dependencies
The header has no direct dependency beyond namespace declarations. Implementation dependencies are isolated in `Relocations.cpp`.

## Integration Points
This is the interface between writer preparation and relocation semantics. It complements `InputChunk::relocate()`: scanning prepares indices and validates constraints, while relocation application writes computed values later.

## Risks
The narrow API hides required preconditions: chunks should be parsed, liveness should be final, output synthetic sections should exist, and relevant config should be finalized. Calling it too early can miss or overproduce table/GOT/type entries.

## Test/Build Signals
Build signals are simple declaration/definition linkage. Behavioral tests should ensure scanning happens for live chunks only and produces correct type, table, GOT, TLS, and undefined-symbol effects before output writing.
