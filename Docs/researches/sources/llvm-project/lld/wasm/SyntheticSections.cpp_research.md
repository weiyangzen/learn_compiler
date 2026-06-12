# Research: sources/llvm-project/lld/wasm/SyntheticSections.cpp

## Purpose
Implements binary emission for WebAssembly synthetic sections. It serializes section bodies, metadata subsections, imports, types, memory/table/global/tag/function declarations, exports, names, producers, target features, relocations, build IDs, and dynamic-linking metadata.

## Important APIs/Data Structures
- `OutStruct out` is the global synthetic-section registry.
- Local `SubSection` buffers custom-section subsections before writing length-prefixed payloads.
- `DylinkSection`, `TypeSection`, `ImportSection`, `GlobalSection`, `LinkingSection`, `NameSection`, and related classes implement `writeBody` and population helpers.
- `BuildIdSection` reserves a placeholder and later writes the final hash bytes.

## Control Flow
The writer populates section objects first. During finalization, `writeBody` methods serialize count-prefixed wasm payloads. Import addition deduplicates by typed `ImportKey` and assigns import indexes. Global/table/function/tag sections assign or emit indexes after import counts are known. Custom metadata sections build subsections for symbol tables, segment info, init funcs, comdats, name maps, producer info, features, and dylink records.

## Dependencies
Uses local `InputChunks`, `InputElement`, `OutputSegment`, `SymbolTable`, and `WriterUtils` helpers plus LLVM wasm constants and support utilities. Relies heavily on global `ctx`, `symtab`, and `out` state.

## Integration Points
Consumed by `Writer.cpp` during section construction and final output writing. `ImportSection` affects all wasm index spaces. `GlobalSection` generates GOT relocation code used by synthetic relocation functions. `LinkingSection` is the relocatable-output metadata bridge. `NameSection` and `ProducersSection` integrate debug/tool metadata from input objects.

## Risks
Ordering is critical: import section must be sealed before count getters, type section must contain signatures before imports/functions/tags write, and build-id placeholder pointer is only valid after `writeTo`. Compact import grouping assumes same-module imports are adjacent. Extended-const, PIC, TLS, shared-memory, and stub-function paths have subtle index and initialization semantics.

## Test/Build Signals
Build signals include wasm lld compilation and assertions in debug builds. Behavioral signals include tests for dynamic linking metadata, compact imports, memory64/page-size flags, shared-memory datacount, TLS/global GOT relocations, name/producers stripping, reloc sections, comdat metadata, and build-id modes.
