# Research: sources/linux/lib/zstd/compress/zstd_fast.c

## Purpose
`zstd_fast.c` implements Zstd's single-hash-table fast match finder. It populates hash tables and parses input blocks into `SeqStore_t` sequences for no-dictionary, attached-dictionary-match-state, and external-dictionary modes.

## Important APIs/data structures
Exported functions are `ZSTD_fillHashTable()`, `ZSTD_compressBlock_fast()`, `ZSTD_compressBlock_fast_dictMatchState()`, and `ZSTD_compressBlock_fast_extDict()`. The implementation operates on `ZSTD_MatchState_t`, its `window`, `hashTable`, `dictMatchState`, `cParams`, `nextToUpdate`, and `prefetchCDictTables` fields. It writes `SeqStore_t` entries through `ZSTD_storeSeq()` and maintains repeat offsets in the caller-provided `rep` array. Internal helpers include CDict and CCtx hash-table filling variants plus `ZSTD_match4Found_cmov()` and `ZSTD_match4Found_branch()`.

## Control flow
Hash-table filling has two formats. CDict filling stores tagged indexes using short-cache tag bits and `ZSTD_writeTaggedIndex()`. CCtx filling stores raw indexes. Both advance by a fixed step of three positions and optionally fill intermediate empty entries for full loading.

The no-dictionary compressor uses a pipelined search loop over positions `ip0` through `ip3` to overlap hash, lookup, load, and compare work. It checks repcode matches, then hash matches, stores matching sequences, counts backward and forward match length, inserts nearby positions, and immediately consumes repeated repcode matches. It selects conditional-move or branch match checks based on `windowLog`.

The dict-match-state variant checks current-prefix matches and tagged CDict matches. It translates dictionary indexes into current-context offsets with `dictIndexDelta`, optionally prefetches CDict tables, and only uses dict matches in cases matching ext-dict parse behavior. The ext-dict variant interprets table indexes against either `dictBase` or `base`, falls back to the no-dictionary variant when the external dictionary has been invalidated, and uses two-segment match counting across dictionary and prefix.

## Dependencies
The file includes `zstd_compress_internal.h` for hash, count, repcode, sequence, and window helpers, and `zstd_fast.h` for public declarations. It uses low-level memory reads, prefetch macros, error-free hot loops, `HASH_READ_SIZE`, `kSearchStrength`, short-cache helpers, and dictionary-mode types.

## Integration points
The block compressor selector calls these functions for fast strategies. The sequence store emitted here is later converted to code tables and entropy-compressed by sequence/literal code. Dictionary construction and context reuse call `ZSTD_fillHashTable()` to prepare match candidates before block parsing. Repeat offsets are returned through `rep` and become part of the next compressed block state.

## Risks
The implementation is performance-sensitive and depends on pointer bounds, intentional loop underflow, and selective overreads up to `HASH_READ_SIZE`. Calling the wrong variant for the active dictionary mode can interpret indexes against the wrong base. Rep offsets outside the current window are temporarily zeroed and later restored; mistakes there corrupt compression history. The cmov path uses inline assembly on x86_64 to avoid unpredictable branches, so compiler and architecture changes need care.

## Test/build signals
Signals include round-trip tests for `ZSTD_fast` with minMatch values 3/4 through 7, small blocks near `HASH_READ_SIZE`, long runs of incompressible data, repeated repcode-heavy inputs, attached dictionaries, ext-dict mode, contiguous and non-contiguous window updates, and builds on x86_64 and non-x86 targets to cover both match-check implementations.
