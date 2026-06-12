# Research: sources/llvm-project/lld/wasm/InputChunks.h

## Purpose
`InputChunks.h` defines the linker’s unit of wasm input content. A chunk is an indivisible function body, data segment, custom section, mergeable input section, or synthetic merged section that can be assigned output offsets, marked live/dead, written to output, and relocated.

## Important APIs/Data Structures
The base `InputChunk` stores name/debug name, owning `ObjFile`, relocation array, alignment, flags, COMDAT index, output section/segment placement, liveness, and discard state. Derived types are `InputSegment`, `MergeInputChunk`, `SyntheticMergedChunk`, `InputFunction`, `SyntheticFunction`, and `InputSection`. `SectionPiece` stores compact metadata for split mergeable strings. Public APIs expose `getSize`, `getInputSize`, `writeTo`, `relocate`, `getOffset`, `getChunkOffset`, `getVA`, `writeRelocations`, `generateRelocationCode`, and relocation/liveness helpers.

## Control Flow
`ObjFile::parse()` constructs chunk objects from wasm code, data, and custom sections. The writer and output-section code later assign output section offsets, output segment offsets, and segment base addresses. GC toggles the live bits on chunks and pieces. Finalization computes merged-content sizes before `writeTo()` serializes bytes and applies relocations.

## Dependencies
This header depends on `Config`, `InputFiles`, lld diagnostics/LLVM aliases, LLVM `CachedHashString`, `StringTableBuilder`, wasm object definitions, and optional support. It forward-declares `ObjFile`, `OutputSegment`, and `OutputSection` to keep the interface centered on placement and relocation contracts.

## Integration Points
`InputFiles.cpp` creates chunks and assigns relocations. `MarkLive.cpp` follows chunk relocations and marks chunks live. `OutputSegment.cpp` groups data chunks and replaces merge chunks with `SyntheticMergedChunk`s. `OutputSections.cpp` serializes code, data, and custom chunks. `Symbols.cpp` maps defined symbols to their owning chunks.

## Risks
The class hierarchy mixes several layout models: data segments use output segment offsets, merge chunks use piece-to-parent offsets, functions may have compressed output sizes, and custom sections may use tombstone relocation semantics. Callers must not ask for compressed size before `calculateSize()`, and COMDAT/discarded chunks must be filtered before layout.

## Test/Build Signals
Build failures will show missing type relationships quickly because this header is included broadly. Behavioral tests should exercise GC, COMDAT discard, data segment layout, function body compression, custom section concatenation, mergeable strings, TLS flags, and relocation preservation.
