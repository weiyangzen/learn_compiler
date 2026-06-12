# Research: sources/llvm-project/lld/MachO/InputSection.cpp

## Purpose
`InputSection.cpp` implements the behavior of Mach-O input sections after they have been parsed from object files. It routes input sections into the appropriate output containers, computes output offsets and virtual addresses, formats diagnostics, applies relocations while writing contents, manages literal-string and word-literal offset mapping, and provides section classifier helpers.

## Important APIs/Data Structures
The file defines `macho::inputSections` and `macho::inputSectionsOrder`, implements `addInputSection`, `InputSection::getFileSize`, `InputSection::getVA`, `resolveSymbolOffsetVA`, `getLocation`, `getSourceLocation`, `getRelocAt`, `ConcatInputSection::foldIdentical`, `ConcatInputSection::writeTo`, `makeSyntheticInputSection`, `CStringInputSection::splitIntoPieces`/`getOffset`, `WordLiteralInputSection::getOffset`, and helpers such as `isCodeSection`, `isCfStringSection`, `isClassRefsSection`, `isSelRefsSection`, `isEhFrameSection`, and `isGccExceptTabSection`.

## Control Flow
`addInputSection` dispatches by concrete section kind. Concat sections may be diverted into Objective-C relative method-list output or init-offset synthesis before being assigned a concat output section and input order. CString sections are routed into synthetic cstring sections, optionally preserving the input section name. Word literals go to the shared word literal output section. Address computation delegates to each section kind's `getOffset`.

`ConcatInputSection::writeTo` copies raw input bytes, then walks relocations. It handles subtractor/minuend relocation pairs, symbol and input-section referents, GOT-load relaxation, dtrace relocation rewriting, thread-local-variable offsets, chained fixups/rebases, and finally target relocation emission. CString sections split raw data on null terminators, compute optional hashes for deduplication, and map arbitrary input offsets back to `StringPiece` output offsets. Word literals derive merged-literal offsets from the parent `WordLiteralSection`.

## Dependencies
This file depends on config flags, target relocation attributes and relocation writers, output-section implementations, synthetic sections, symbols, writer state, DWARF caches from `ObjFile`, and section-name constants. It uses LLVM helpers for binary search, xxhash, and error handling.

## Integration Points
The writer calls `writeTo` when emitting concat input sections. Layout depends on `inputSectionsOrder`, `parent`, and `outSecOff`. Dead stripping, ICF, Objective-C metadata emission, cstring merging, word literal merging, chained fixups, TLV layout, and diagnostics all depend on these methods. `resolveSymbolOffsetVA` is a central policy point for branches, GOT, TLV, and ordinary symbol relocations.

## Risks
Relocation writing is target-sensitive and assumes paired relocations appear in valid order. `getStringPiece` and word-literal offsets fatal on out-of-range references, so malformed relocation addends surface here. `addInputSection` mutates global ordering and parentage; adding new special sections requires preserving deterministic ordering. ICF folding clears symbols from redundant sections and resets unwind entries, which can affect map output, dead stripping, and unwind synthesis. Diagnostics depend on optional DWARF and subsection offset recovery.

## Test/Build Signals
Relevant tests include relocation emission, GOT relaxation, chained fixups, TLV relocations, cstring dedup/tail merging, word literal merging, ICF, Objective-C relative method lists, init offsets, and source-location diagnostics. No build or tests were run for this research report.
