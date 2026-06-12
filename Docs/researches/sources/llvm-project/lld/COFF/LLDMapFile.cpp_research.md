# Research: sources/llvm-project/lld/COFF/LLDMapFile.cpp

## Purpose
`LLDMapFile.cpp` implements `/lldmap`, an LLD-specific hierarchical map file that lists output sections, input sections, input files, and symbols with address, size, and alignment columns.

## Important APIs and Data Structures
The exported API is `writeLLDMapFile(const COFFLinkerContext &ctx)`. Helper types include `SymbolMapTy`, a `DenseMap` from `SectionChunk *` to `DefinedRegular *` vectors. Helpers collect symbols, group them by section, pre-render symbol strings in parallel, and write formatted line headers.

## Control Flow
`writeLLDMapFile` returns immediately if no `/lldmap` output path is configured. Otherwise it opens the output file, gathers all non-section-definition `DefinedRegular` symbols from object files, groups and sorts them by section/RVA, precomputes string forms, prints a header line, then walks `ctx.outputSections`, each section's chunks, and symbols belonging to each `SectionChunk`.

## Dependencies
The file depends on `COFFLinkerContext`, `SymbolTable`, `Symbols`, `Writer`, LLD error handling, LLVM parallel utilities, time profiling, and raw streams.

## Integration Points
It reads final layout information from output sections and chunks after layout decisions have assigned RVAs. It also uses `toString(ctx, *sym)` for symbol presentation. The output is diagnostic/reporting only and does not feed back into linking.

## Risks
Only `SectionChunk`s are printed under output sections, so synthetic chunks are omitted from the hierarchical input-section display. Symbol collection walks object-file symbol tables and may miss linker-synthesized symbols that are not `DefinedRegular`. Determinism depends on stable sorting and stable input iteration.

## Test and Build Signals
Tests should compare `/lldmap` output for section hierarchy, symbol ordering, archive object names, and omitted section-definition symbols. Build failures typically follow changes in `OutputSection`, `SectionChunk`, `DefinedRegular`, or `toString` APIs.

