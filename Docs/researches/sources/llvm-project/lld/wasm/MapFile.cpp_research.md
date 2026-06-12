# Research: sources/llvm-project/lld/wasm/MapFile.cpp

## Purpose
`MapFile.cpp` implements the wasm `-Map`/`--print-map` output. It writes a hierarchical report of output sections, input chunks or segments, and live symbols with address, file offset, and size columns.

## Important APIs/Data Structures
The public API is `lld::wasm::writeMapFile(ArrayRef<OutputSection *>)`. Helpers include `writeHeader`, `getSymbols`, `getSectionSyms`, and `getSymbolStrings`. `SymbolMapTy` maps `InputChunk *` to symbols located in that chunk. The code handles `CodeSection`, `DataSection`, and `GlobalSection` specially.

## Control Flow
If no map file is configured, `writeMapFile()` returns immediately. Otherwise it opens the map file, collects live non-section symbols from object files, groups them by chunk, precomputes symbol display strings in parallel, writes a column header, then walks output sections. Code sections print each function chunk and its symbols. Data sections print output segments, input chunks, and symbols. Global sections print assigned global indices.

## Dependencies
This file depends on input elements/files, output sections/segments, symbols, synthetic sections, LLVM parallel utilities, and raw streams. It also uses `ctx.objectFiles` and `ctx.arg.mapFile`.

## Integration Points
The writer calls `writeMapFile()` after output section layout has assigned offsets and sizes. `Symbols.cpp` provides symbol-to-chunk mapping and demangled names. `OutputSections.cpp` and `OutputSegment.cpp` provide section/segment offsets, sizes, and names.

## Risks
Map output is only as accurate as completed layout; calling it before offsets are finalized would produce zero or invalid positions. It currently has TODO coverage gaps for other section/symbol types. Parallel stringification must avoid mutating shared linker state. Symbols without chunks are skipped in the precomputed string path.

## Test/Build Signals
Tests should verify `-Map=file` and `--print-map`, code/data/global entries, demangling toggles, archive/object display names, live symbol filtering, data symbol VMA and file-offset calculations, and behavior when the map file cannot be opened.
