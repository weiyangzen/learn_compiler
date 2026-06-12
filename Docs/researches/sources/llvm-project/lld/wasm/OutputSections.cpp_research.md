# Research: sources/llvm-project/lld/wasm/OutputSections.cpp

## Purpose
`OutputSections.cpp` implements serialization and final size computation for wasm code, data, and custom output sections. It builds section headers, assigns input chunk offsets within output sections, and writes section payloads to the final buffer.

## Important APIs/Data Structures
Important APIs include `toString(OutputSection)`, `OutputSection::getSectionName`, `OutputSection::createHeader`, `CodeSection::finalizeContents`, `CodeSection::writeTo`, `DataSection::finalizeContents`, `DataSection::writeTo`, `DataSection::isNeeded`, `CustomSection::finalizeInputSections`, `CustomSection::finalizeContents`, and `CustomSection::writeTo`. The main data structures are `OutputSection`, `CodeSection`, `DataSection`, `CustomSection`, `OutputSegment`, `InputFunction`, `InputChunk`, `MergeInputChunk`, and `SyntheticMergedChunk`.

## Control Flow
Each section finalizes before writing. Code finalization writes the function count, assigns each function `outputSec` and `outSecOff`, calculates compressed sizes if needed, and creates the section header. Data finalization counts required output segments, emits data segment headers/init expressions, assigns segment section offsets and input chunk offsets, then creates the section header. Custom finalization folds merge chunks into a synthetic merged chunk, writes the custom section name, aligns chunks, and computes payload size. `writeTo()` copies headers and delegates payload writing to input chunks.

## Dependencies
This file depends on chunk, element, file, output segment, and writer utilities, lld diagnostics/memory, LLVM Twine, wasm constants, and LEB128 encoding.

## Integration Points
Writer code owns the output section list and calls finalization/writing. `InputChunks.cpp` writes and relocates chunk bodies using offsets assigned here. `OutputSegment.cpp` finalizes data segment contents before data-section serialization. `MapFile.cpp` reads section offsets and child layout for reporting.

## Risks
Section size must fit wasm’s 32-bit section-size encoding. Code relocation compression requires size calculation before offsets are used. PIC data segment init expressions differ depending on `extendedConst`. BSS emission depends on `OutputSegment::requiredInBinary()`. Custom-section merge handling duplicates some output-segment logic and can drift.

## Test/Build Signals
Tests should verify code section function counts, data segment active/passive/PIC headers, BSS omission/emission, custom section concatenation and alignment, mergeable custom sections, relocation counts in relocatable output, section overflow diagnostics, and wasm32/wasm64 init expression encoding.
