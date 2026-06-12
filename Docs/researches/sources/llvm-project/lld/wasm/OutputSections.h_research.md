# Research: sources/llvm-project/lld/wasm/OutputSections.h

## Purpose
`OutputSections.h` declares the wasm output section abstraction and concrete code, data, and custom section types. It defines the writer-facing contract for finalization, sizing, serialization, relocation emission, and needed-section filtering.

## Important APIs/Data Structures
`OutputSection` stores section type, name, generated header, section index, optional section symbol, and file offset. Virtual APIs include `isNeeded`, `getSize`, `getOffset`, `writeTo`, `finalizeContents`, relocation counting, and relocation writing. `CodeSection` wraps `ArrayRef<InputFunction *>`. `DataSection` wraps `ArrayRef<OutputSegment *>`. `CustomSection` wraps input chunks and maintains payload/name data.

## Control Flow
The writer creates concrete output sections, calls `finalizeContents()` to compute headers and child offsets, assigns file offsets with `setOffset()`, then calls `writeTo()`. For relocatable output, relocation counters and writers expose per-section relocation records.

## Dependencies
The header depends on `InputChunks`, `WriterUtils`, lld diagnostics/LLVM aliases, and LLVM dense maps. It forward-declares `OutputSegment` and participates in `lld::toString(const wasm::OutputSection &)`.

## Integration Points
`InputChunk` instances store `OutputSection *` pointers assigned by these classes. `MapFile` prints section layout through this interface. Writer and synthetic-section code use `sectionSym` and section indices. `Relocations` and chunk relocation emission feed section relocation data.

## Risks
The abstract API requires concrete sections to keep header, body size, and child offsets consistent. `getSize()` includes headers, while many child offsets are body-relative; confusing those coordinate systems risks corrupt output or map files. `sectionSym` must be initialized by writer logic before section-symbol relocation emission.

## Test/Build Signals
Build signals include successful subclass overrides. Behavioral tests should cover needed/empty sections, relocation counts, code/data/custom serialization, map layout, and relocatable links with custom section relocations.
