# Research: sources/linux/lib/zstd/compress/zstd_lazy.c

## Purpose

`zstd_lazy.c` implements the greedy, lazy, lazy2, and btlazy2 block compressors for the kernel zstd encoder. It is the match-finding and parsing layer for non-optimal strategies, converting an input block plus match state into sequences stored in `SeqStore_t`.

The file supports several match-finder families: hash chains, binary trees, SIMD/SWAR row hash tables, external dictionaries, dictionary match states, and dedicated dictionary search structures.

## Important APIs/Data Structures

- Public compressor entry points include `ZSTD_compressBlock_greedy*()`, `ZSTD_compressBlock_lazy*()`, `ZSTD_compressBlock_lazy2*()`, and `ZSTD_compressBlock_btlazy2*()` variants for no dictionary, external dictionary, dictionary match state, dedicated dictionary search, and row match finder modes.
- `ZSTD_insertAndFindFirstIndex()` inserts prefix positions into `ms->hashTable`/`ms->chainTable` and returns the first candidate for hash-chain search.
- `ZSTD_row_update()` fills row-hash structures during dictionary loading.
- `ZSTD_dedicatedDictSearch_lazy_loadDictionary()` builds the dedicated dictionary hash/cache/chain layout used by lazy strategies.
- `ZSTD_preserveUnsortedMark()` is declared in the header for index reduction support, while this file relies on `ZSTD_DUBT_UNSORTED_MARK` in the DUBT path.
- Core state is held in `ZSTD_MatchState_t`: `window`, `cParams`, `hashTable`, `chainTable`, `tagTable`, `hashCache`, `rowHashLog`, `hashSalt`, `nextToUpdate`, `dictMatchState`, and `lazySkipping`.
- Match offsets are represented with zstd's offBase encoding through `OFFSET_TO_OFFBASE()`, `OFFBASE_TO_OFFSET()`, and repcode offBase constants.

## Control Flow

The main parser is `ZSTD_compressBlock_lazy_generic()`. It initializes dictionary/prefix bounds, repcode state, lazy-skipping state, and optionally the row hash cache. The match loop checks repcode matches, calls `ZSTD_searchMax()` for the configured match finder, skips faster through incompressible regions, optionally performs one or two lazy lookahead searches, rewinds match starts when possible, emits sequences with `ZSTD_storeSeq()`, then consumes immediate repcode matches.

`ZSTD_searchMax()` dispatches through compile-time-like switch matrices to generated wrappers for hash-chain, binary-tree, or row-hash search, specialized by dictionary mode and minimum match length. The code intentionally uses switch dispatch instead of indirect function pointers for kernel performance under branch-mitigation costs.

Hash-chain search uses `ZSTD_HcFindBestMatch()`, which catches up the rolling insertion state and then walks `chainTable` until search attempts, chain bounds, or window limits are exhausted. It can continue into a dedicated dictionary search structure or dictionary match state.

Binary-tree search uses `ZSTD_updateDUBT()`, `ZSTD_insertDUBT1()`, and `ZSTD_DUBT_findBestMatch()`. It first sorts any delayed unsorted candidates, then performs lexicographic tree traversal while tracking best match length and updating `nextToUpdate` to skip repetitive patterns.

Row-hash search stores one-byte tags in `tagTable` rows and positions in parallel `hashTable` rows. `ZSTD_row_getMatchMask()` uses SSE2, NEON, or SWAR to find tag hits, then validates full matches and inserts the current position into the row.

`ZSTD_compressBlock_lazy_extDict_generic()` mirrors the generic parser for external dictionary windows, using two-segment match counting and stricter offset/window validation.

## Dependencies

- Includes `zstd_compress_internal.h`, `zstd_lazy.h`, and `../common/bits.h`.
- Relies on common zstd helpers such as `ZSTD_hashPtr()`, `ZSTD_hashPtrSalted()`, `ZSTD_count()`, `ZSTD_count_2segments()`, `ZSTD_storeSeq()`, `ZSTD_getLowestMatchIndex()`, `ZSTD_getLowestPrefixIndex()`, repcode macros, debug/assert macros, and memory access helpers.
- Architecture-specific paths depend on SSE2 or ARM NEON feature macros; portable SWAR is the fallback.
- Compile-time feature exclusions (`ZSTD_EXCLUDE_*_BLOCK_COMPRESSOR`) gate exported wrappers.

## Integration Points

- Entry points are selected by higher-level compression code through the macros declared in `zstd_lazy.h`.
- `ZSTD_ldm_blockCompress()` can use these block compressors as the secondary compressor for literals between LDM sequences.
- Dictionary loading code can call `ZSTD_row_update()` or `ZSTD_dedicatedDictSearch_lazy_loadDictionary()` to prepare match state tables.
- The binary tree code shares concepts with `zstd_opt.c`, but this file emits immediate greedy/lazy sequences rather than building an optimal parse table.

## Risks

- Pointer arithmetic is performance-critical and guarded mostly by assertions; invalid `window`/`dictLimit`/`lowLimit` state can lead to unsafe reads.
- Row-hash logic depends on row alignment, circular row heads, tag-table invariants, and architecture-specific mask generation.
- Dedicated dictionary search packs chain pointers and counts into one `U32`; incorrect hash/table sizing would corrupt search coverage.
- Lazy skipping deliberately trades ratio for speed after long incompressible runs; changes can alter compression ratio and table update consistency.
- External dictionary paths must correctly handle matches crossing dictionary and prefix segments.

## Test/Build Signals

- Build coverage should include combinations of greedy, lazy, lazy2, btlazy2, row match finder, no dictionary, extDict, dictMatchState, and dedicated dictionary search when those feature macros are enabled.
- Runtime validation should compress/decompress repetitive data, incompressible data, dictionary-backed inputs, and blocks near match/window boundaries.
- Debug builds exercise many `assert()` contracts around alignment, bounds, match ordering, and `nextToUpdate`.
- Performance regressions are plausible from small loop-layout or dispatch changes, especially in the aligned match loop and row-hash mask paths.
