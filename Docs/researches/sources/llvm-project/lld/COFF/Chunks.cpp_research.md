# Research: sources/llvm-project/lld/COFF/Chunks.cpp

## Purpose

`Chunks.cpp` implements many COFF chunk types and relocation writers used to turn input object sections and synthetic linker data into PE/COFF output bytes. It covers section copying, architecture-specific relocation application, base relocations, import/range thunks, mergeable chunks, MinGW pseudo-relocations, ARM64EC/ARM64X metadata, and dynamic relocation tables.

## Important APIs and Data Structures

Major classes and functions include `SectionChunk`, `CommonChunk`, `StringChunk`, `ImportThunkChunk*`, `RangeExtensionThunkARM*`, `LocalImportChunk`, `RVATableChunk`, `RVAFlagTableChunk`, `ECCodeMapChunk`, `PseudoRelocTableChunk`, `BaserelChunk`, `MergeChunk`, `AbsolutePointerChunk`, `ECExportThunkChunk`, `CHPECodeRangesChunk`, `CHPERedirectionChunk`, `ImportThunkChunkARM64EC`, `Arm64XDynamicRelocEntry`, and `DynamicRelocsChunk`. Relocation helpers handle x86, x64, ARM, and ARM64 relocation encodings.

## Control Flow

`SectionChunk` construction records input relocations, names, alignment, data/liveness, and machine overrides. `writeTo` copies section bytes and applies each relocation through `applyRelocation`, which resolves the target symbol, checks discarded-section cases, computes S/P/image-base values, and dispatches by architecture. Other methods sort relocations, relocate subsections, gather base relocations or pseudo-relocations, and manage associative COMDAT children. Synthetic chunks write fixed machine-code thunks, RVA tables, relocation blocks, merged strings, CHPE/ARM64X metadata, or dynamic relocation records.

## Dependencies

The file depends on COFF backend headers for chunks, context, input files, symbol table, symbols, and writer, plus LLVM ADTs, COFF binary format/object support, endian helpers, debug utilities, and raw streams.

## Integration Points

`Chunks.cpp` sits in the writer's core path: input `ObjFile` sections become `SectionChunk`s, symbols point at chunks, output sections lay them out, and final writing asks chunks to emit bytes and relocation records. It integrates with GC/ICF through `live` and `repl`, with MinGW auto-import, with ARM64EC/ARM64X hybrid metadata, and with loader relocation generation.

## Risks

Relocation math is architecture- and instruction-encoding-sensitive; off-by-one PC adjustments or range checks can produce invalid binaries. Discarded-section diagnostics must avoid debug-info false positives while catching real invalid references. ARM64EC/ARM64X dynamic relocation state is subtle. Merge chunks must preserve alignment and deduplicate only safe contents. Base relocation collection must match Windows loader expectations.

## Test and Build Signals

Signals include successful COFF backend builds and broad lld COFF test coverage for x86/x64/ARM/ARM64 relocations, COMDAT GC/ICF, debug sections, MinGW pseudo-relocs, import thunks, base relocations, mergeable sections, and ARM64EC/ARM64X output.
