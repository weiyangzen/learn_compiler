# Research: sources/llvm-project/lld/COFF/DLL.h

## Purpose

`DLL.h` declares the public COFF DLL import, delay-load import, and export table construction interfaces. It hides the concrete table chunk classes implemented in `DLL.cpp` while exposing the vectors of generated chunks that later writer phases place into output sections.

## Important APIs and data structures

- `IdataContents` accumulates normal DLL imports through `add(DefinedImportData *)`, reports emptiness, and materializes import table chunks with `create(COFFLinkerContext &)`. It exposes vectors for import directories, lookup table entries, import address table entries, hint/name chunks, DLL name chunks, ARM64EC auxiliary IAT entries, and auxiliary IAT copy chunks.
- `DelayLoadContents` owns delay-load state for one `COFFLinkerContext`. It accumulates imports, creates all chunks with `create`, and returns grouped chunk lists through `getChunks`, `getDataChunks`, `getCodeChunks`, `getCodePData`, `getCodeUnwindInfo`, `getAuxIat`, and `getAuxIatCopy`.
- `DelayLoadContents::getDirRVA` and `getDirSize` expose the delay import directory location and byte size for PE data directory emission.
- Private delay-load factories `newThunkChunk`, `newTailMergeChunk`, and `newTailMergePDataChunk` select architecture-specific synthesized code/data chunks.
- `createEdataChunks(SymbolTable &, std::vector<Chunk *> &)` creates export table chunks for the given symbol table.

## Control flow

Callers add resolved import symbols to `IdataContents` or `DelayLoadContents`. After symbol resolution and configuration are stable, `create` converts those symbols into chunk vectors. The writer then consumes the vectors in section-specific order and later uses `getDirRVA`/`getDirSize` for PE header data directories. Export generation is a one-shot function that appends export chunks to a caller-owned vector.

## Dependencies

The header includes `Chunks.h` and `Symbols.h` because its public fields and methods use `Chunk`, `DefinedImportData`, `SymbolTable`, and `COFFLinkerContext`. It relies on the chunk allocation and layout model from `Chunks.h` but keeps implementation-only chunk subclasses private to `DLL.cpp`.

## Integration points

- Normal imports populate `.idata`-style directory, lookup, address, hint/name, and DLL-name chunks.
- Delay-load imports populate data chunks, code thunks, unwind/pdata chunks, and auxiliary IAT chunks.
- The PE writer uses directory RVA and size values for import and delay import data directories.
- ARM64EC import support consumes the auxiliary IAT accessors.
- Export support integrates with `SymbolTable::exports` through `createEdataChunks`.

## Risks

The public vectors expose ordering as an implicit contract. Writer code must place directory, lookup, address, hint/name, DLL-name, code, pdata, unwind, and auxiliary chunks in compatible sections and must call `create` before reading generated vectors. `getDirRVA` assumes at least one delay directory chunk exists, so callers must not query it for an empty delay-load set. Because raw `Chunk *` pointers are allocator-owned elsewhere, lifetime depends on the surrounding linker context.

## Test/build signals

Tests should exercise empty and non-empty import sets, normal versus delay-loaded imports, import-by-name versus import-by-ordinal, generated auxiliary IAT vectors, and export table generation. Build errors in this header usually reflect changed chunk or symbol interfaces; behavioral validation requires checking final PE data directories and table contents.
