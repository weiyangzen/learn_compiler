# Research: sources/llvm-project/lld/wasm/InputChunks.cpp

## Purpose
`InputChunks.cpp` implements relocation application, size calculation, relocation emission for relocatable output, runtime relocation code generation, and mergeable string chunk processing for wasm input chunks. It turns raw per-function, per-data-segment, and custom-section bytes into output-ready bytes with corrected indices, addresses, and optional compressed LEB relocations.

## Important APIs/Data Structures
Important APIs include `relocTypeToString`, `relocIs64`, `InputChunk::writeTo`, `InputChunk::relocate`, `InputChunk::writeRelocations`, `InputFunction::calculateSize`, `InputFunction::writeCompressed`, `InputChunk::generateRelocationCode`, `MergeInputChunk::splitIntoPieces`, `MergeInputChunk::getParentOffset`, and `SyntheticMergedChunk::finalizeContents`. Core data structures are `InputChunk`, `InputFunction`, `MergeInputChunk`, `SectionPiece`, `SyntheticMergedChunk`, wasm `WasmRelocation`, and LLVM `StringTableBuilder`.

## Control Flow
Normal output writing calls `InputChunk::writeTo()`, which copies raw data or writes compressed function bytes, then applies static relocations through `relocate()`. `relocate()` asks the owning `ObjFile` for new relocation values and writes fixed-width or LEB encodings. Relocatable links call `writeRelocations()` to translate relocation offsets, symbol/type indices, and addends. With `--compress-relocations`, functions first call `calculateSize()` so output layout accounts for shorter encodings, then `writeCompressed()` rewrites the function body. Mergeable string chunks split into null-terminated `SectionPiece`s, and synthetic merged chunks build deduplicated string-table content.

## Dependencies
This implementation depends on `Config`, `OutputSegment`, `WriterUtils`, lld diagnostics, LLVM LEB128 encoding, endian writes, xxHash, wasm relocation definitions, and `ObjFile` relocation translation methods from `InputFiles.cpp`.

## Integration Points
Output sections call `calculateSize()`, `writeTo()`, and `writeRelocations()`. `MarkLive` sets chunk and piece liveness that affects relocation counting and merge output. `Relocations.cpp` scans the same relocation arrays before final writing. `OutputSegment` and `CustomSection` call merge finalization and assign output offsets consumed here by `getOffset()` and `getVA()`.

## Risks
Relocation width and value handling is fragile, especially compressed relocations that remove padding and must be computed before section layout is finalized. Runtime relocation generation only supports selected data-section relocation types. Mergeable strings must be null-terminated and split without allocator use in parallel contexts. Tombstone values for debug relocations must not create valid-looking code ranges.

## Test/Build Signals
Useful signals include wasm relocation tests for every relocation type, relocatable `-r` relocation preservation, `--compress-relocations` size/output tests, debug tombstone tests, PIC/shared runtime relocation tests, mergeable `.debug_str` and string segment tests, and sanitizer/assert builds that catch offset or width mismatches.
