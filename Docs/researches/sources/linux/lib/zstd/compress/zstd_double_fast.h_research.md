# Research: sources/linux/lib/zstd/compress/zstd_double_fast.h

## Purpose
`zstd_double_fast.h` declares the double-fast Zstd block compressor interface. Double-fast uses two hash tables to find short and long matches quickly for strategies that trade some CPU for better ratio than the single fast matcher.

## Important APIs/data structures
When `ZSTD_EXCLUDE_DFAST_BLOCK_COMPRESSOR` is not defined, the header declares `ZSTD_fillDoubleHashTable()`, `ZSTD_compressBlock_doubleFast()`, `ZSTD_compressBlock_doubleFast_dictMatchState()`, and `ZSTD_compressBlock_doubleFast_extDict()`. It also maps `ZSTD_COMPRESSBLOCK_DOUBLEFAST*` macros to these functions. When excluded, those macros resolve to `NULL`, allowing selection tables to compile without the implementation.

The APIs operate on `ZSTD_MatchState_t`, `SeqStore_t`, repeat-offset arrays, source pointers, and source sizes. The match state owns both `hashTable` and `chainTable`, used as long and small hash tables in the implementation.

## Control flow
The header has conditional declaration flow controlled by `ZSTD_EXCLUDE_DFAST_BLOCK_COMPRESSOR`. No runtime logic is present.

## Dependencies
It includes `../common/mem.h` for `U32` and `zstd_compress_internal.h` for the compression context, match state, sequence store, and repeat-code constants.

## Integration points
The block-compressor selector can use the macro names from this header to install double-fast functions for the appropriate strategy and dictionary mode. Dictionary-loading code uses `ZSTD_fillDoubleHashTable()` to prepopulate both hash tables for CDict or CCtx reuse.

## Risks
The exclusion macro changes function availability, so selection code must tolerate `NULL` macro values. Callers must allocate and initialize both hash tables with sizes matching `hashLog` and `chainLog`; using a match state configured for the single fast matcher would corrupt memory or lose matches.

## Test/build signals
Build matrix signals should include both normal and `ZSTD_EXCLUDE_DFAST_BLOCK_COMPRESSOR` builds. Runtime tests should cover no-dictionary, attached dictionary, and ext-dict double-fast compression, and verify that selection tables do not call `NULL` functions when the compressor is excluded.
