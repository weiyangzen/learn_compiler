# Research: sources/linux/lib/zstd/compress/zstd_double_fast.c

## Purpose
`zstd_double_fast.c` implements the double-fast match finder, which uses both a long hash table and a small hash table to find better matches than the single fast path while staying relatively cheap. It emits `SeqStore_t` sequences for no-dictionary, attached-dictionary-match-state, and external-dictionary modes.

## Important APIs/data structures
When `ZSTD_EXCLUDE_DFAST_BLOCK_COMPRESSOR` is not set, exported functions are `ZSTD_fillDoubleHashTable()`, `ZSTD_compressBlock_doubleFast()`, `ZSTD_compressBlock_doubleFast_dictMatchState()`, and `ZSTD_compressBlock_doubleFast_extDict()`. The implementation treats `ms->hashTable` as the long-match table and `ms->chainTable` as the small-match table. It uses `ZSTD_MatchState_t`, `ZSTD_compressionParameters`, `ZSTD_window_t`, `SeqStore_t`, repeat offsets, short-cache tagged dictionary tables, and the shared hash/count/store helpers from `zstd_compress_internal.h`.

## Control flow
Double hash-table filling updates both large and small hash tables. For CDict tables it stores tagged indexes for short-cache filtering; for CCtx tables it stores raw indexes. The large table hashes eight-byte candidates, while the small table hashes the configured minimum match length.

The no-dictionary parser checks a repcode at `ip + 1`, then tries an eight-byte long-table match, then a small-table match. If a small match is found, it probes the long table at `ip + 1` and switches to that match if it is longer. On a match it counts backward and forward, stores the sequence, inserts complementary positions, and consumes immediate repcode matches. Step size increases as the parser skips farther from the last anchor.

The dict-match-state parser extends the same logic with CDict long and small tables, tag comparisons, index translation with `dictIndexDelta`, optional CDict table prefetching, and two-segment match counting. The ext-dict parser chooses candidate bases from `dictBase` or `base`, falls back to no-dictionary mode when the external dictionary is invalid, and handles dictionary/prefix match boundaries.

## Dependencies
The file includes `zstd_compress_internal.h` and `zstd_double_fast.h`. It depends on `ZSTD_hashPtr()`, `ZSTD_count()`, `ZSTD_count_2segments()`, `ZSTD_storeSeq()`, `ZSTD_getLowestPrefixIndex()`, `ZSTD_getLowestMatchIndex()`, `ZSTD_index_overlap_check()`, short-cache helpers, `PREFETCH_L1()`, and the `OFFSET_TO_OFFBASE()`/`REPCODE1_TO_OFFBASE` encoding convention.

## Integration points
The block-compressor selector uses these functions for double-fast-capable strategies and dictionary modes. Dictionary loading uses `ZSTD_fillDoubleHashTable()` so CDicts and contexts can seed both tables before parsing. Emitted sequences feed the same downstream literal and sequence entropy compression as other match finders, and updated rep offsets become the next block's compression history.

## Risks
The two-table parser has more state consistency requirements than the single fast path: both tables must be allocated and sized from `hashLog` and `chainLog`, and complementary insertion must keep them synchronized enough for future matches. Candidate indexes can refer to prefix or dictionary spaces, so base selection errors become out-of-bounds reads. The short-match-to-long-match upgrade changes parse decisions and must preserve offset and backward-count correctness. Exclusion by `ZSTD_EXCLUDE_DFAST_BLOCK_COMPRESSOR` must remain consistent with selector macros.

## Test/build signals
Useful tests include no-dictionary, dict-match-state, and ext-dict compression with double-fast selected; all supported `minMatch` specializations; CDict table prefill with fast and full loading; data with competing short and long matches; immediate repcode chains; invalidated ext-dict fallback; and build coverage with `ZSTD_EXCLUDE_DFAST_BLOCK_COMPRESSOR` both enabled and disabled.
