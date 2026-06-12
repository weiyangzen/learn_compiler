# Research: sources/llvm-project/lld/ELF/MapFile.cpp

## Purpose
`MapFile.cpp` implements the `-Map` and `--cref` reporting features for lld's ELF backend. It emits a hierarchical view of output sections, input sections, script assignments/data commands, and symbols, plus an optional GNU ld-style cross-reference table showing where global symbols are defined and referenced.

## Important APIs/Data Structures
- `writeHeader` prints VMA, LMA, size, and alignment columns in 32-bit or 64-bit width.
- `getSymbols` collects non-section live `Defined` symbols from object files, including copy-relocation or synthetic BSS cases.
- `getSectionSyms` maps `SectionBase *` to sorted `(Defined *, VA)` lists and deduplicates symbols that share canonical PLT/copy-relocation entries.
- `getSymbolStrings` precomputes formatted symbol lines in parallel because demangling/stringification is expensive.
- `printEhFrame` emits compacted `.eh_frame` CIE/FDE pieces by coalescing adjacent pieces from the same input section.
- `writeMapFile` walks `ctx.script->sectionCommands` and prints top-level assignments, output sections, input section descriptions, EH-frame pieces, byte commands, nested assignments, and section symbols.
- `writeCref` builds a `MapVector<Symbol *, SetVector<InputFile *>>` for shared and global defined symbols and prints defining file followed by using files.
- `writeMapAndCref` opens the auxiliary output and dispatches map and/or cref writing.

## Control Flow
When requested, `writeMapAndCref` opens the map output path or stdout. Map generation first gathers and formats symbol data, then iterates the script command order so output mirrors final layout. For each output section it prints the section row, then each input section and its sorted symbols; special handling prints EH-frame pieces instead of a single synthetic row. Cross-reference generation separately scans object-file symbol arrays and prints each global/shared symbol with its defining file and distinct referring files.

## Dependencies
The implementation depends on `InputFiles.h`, `LinkerScript.h`, `OutputSections.h`, `Symbols.h`, `SyntheticSections.h`, LLVM `MapVector`, `SetVector`, pointer sets, parallel utilities, time profiling, and raw streams.

## Integration Points
It consumes final linker-script command ordering and assigned addresses from `SymbolAssignment`, `ByteCommand`, `OutputDesc`, `InputSection`, and `EhFrameSection`. It relies on `toStr` formatting for files, sections, and symbols. It reads object-file symbol tables and shared-symbol ownership to produce cross references.

## Risks
Map output assumes layout is finalized; stale `outSecOff`, section sizes, or symbol values would be visible. Symbol collection filters are tuned to avoid section symbols and dead sections while still including copy/synthetic BSS cases. Parallel pre-formatting must not mutate symbol or context state. EH-frame coalescing assumes pieces have valid output offsets and sizes after EH-frame layout.

## Test/Build Signals
Signals include map-file formatting tests for 32-bit and 64-bit links, linker-script assignments and byte commands in maps, live/dead symbol filtering, `.eh_frame` map rows, copy-relocation and synthetic BSS symbol rows, `--cref` output order, stdout map output, and auxiliary-file open error diagnostics.
