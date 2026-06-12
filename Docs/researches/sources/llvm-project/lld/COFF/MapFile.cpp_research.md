# Research: sources/llvm-project/lld/COFF/MapFile.cpp

## Purpose
`MapFile.cpp` implements the COFF `/map` output in a format modeled after Microsoft `link.exe`. It reports program/timestamp metadata, section ranges, public symbols, entry point, static symbols, and optionally exports.

## Important APIs and Data Structures
The exported API is `writeMapFile(COFFLinkerContext &ctx)`. Helpers include `writeHeader`, `writeFormattedTimestamp`, `sortUniqueSymbols`, `getSymbols`, and `getSymbolStrings`. Symbol lists distinguish public/non-static symbols from static symbols and include live import symbols and thunks.

## Control Flow
`writeMapFile` returns if no map output path is configured, opens the file, gathers live symbols from object and import files, deduplicates and sorts by RVA, pre-renders string lines in parallel, prints the header and preferred base, compresses adjacent `SectionChunk` ranges with the same section name for the section table, writes public symbols, prints the entry point if present, prints static symbols, and optionally prints export ordinals/names.

## Dependencies
The file depends on `COFFLinkerContext`, `SymbolTable`, `Symbols`, `Writer`, LLD timers, LLVM path utilities, parallel utilities, time profiling, and raw streams.

## Integration Points
It consumes final layout state from `ctx.outputSections`, chunk RVAs, symbol liveness, import-file liveness, `ctx.symtab.entry`, and `ctx.symtab.exports`. It is a reporting pass and does not mutate link state except timer accounting.

## Risks
Compatibility formatting is observation-based, so whitespace, timestamp text, and symbol file descriptors can be test-sensitive. Address calculations mix RVA, section-relative offset, and image base; absolute and synthetic symbols need special handling. Parallel string rendering must avoid shared mutable stream state.

## Test and Build Signals
Tests should cover map formatting, symbol sorting/deduplication, static symbols, imports, entry point, `/Brepro` timestamp wording, export map info, and archive member names. Build signals follow changes in symbol subclasses, output section APIs, and timer names.

