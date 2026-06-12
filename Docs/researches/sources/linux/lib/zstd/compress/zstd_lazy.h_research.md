# Research: sources/linux/lib/zstd/compress/zstd_lazy.h

## Purpose

`zstd_lazy.h` declares the lazy-family block compressor interface used by the zstd compression core. It exposes greedy, lazy, lazy2, and btlazy2 variants, plus shared helpers for match-table insertion, row-hash dictionary loading, dedicated dictionary search loading, and unsorted binary-tree marker preservation.

## Important APIs/Data Structures

- `ZSTD_LAZY_DDSS_BUCKET_LOG` defines the per-bucket log for dedicated dictionary search structures used by lazy mode.
- `ZSTD_ROW_HASH_TAG_BITS` defines the number of tag bits used by the row-based match finder.
- Shared helpers:
  - `ZSTD_insertAndFindFirstIndex()`
  - `ZSTD_row_update()`
  - `ZSTD_dedicatedDictSearch_lazy_loadDictionary()`
  - `ZSTD_preserveUnsortedMark()`
- Public block compressors are grouped by strategy:
  - Greedy: `ZSTD_compressBlock_greedy*()`
  - Lazy: `ZSTD_compressBlock_lazy*()`
  - Lazy2: `ZSTD_compressBlock_lazy2*()`
  - Binary-tree lazy2: `ZSTD_compressBlock_btlazy2*()`
- Each public function takes `ZSTD_MatchState_t*`, `SeqStore_t*`, repcode array `rep[ZSTD_REP_NUM]`, source pointer, and source size.
- Macro aliases such as `ZSTD_COMPRESSBLOCK_GREEDY` map enabled implementations to function names or to `NULL` when excluded.

## Control Flow

The header itself does not implement control flow. Its conditional declarations mirror the implementation gating in `zstd_lazy.c`: if a compressor family is excluded by macro, callers see a `NULL` macro for that block compressor slot; otherwise they see a concrete function symbol.

The exposed variants indicate the runtime selection matrix used elsewhere: strategy type, row-vs-chain finder, and dictionary mode.

## Dependencies

- Includes `zstd_compress_internal.h` for `ZSTD_MatchState_t`, `SeqStore_t`, `U32`, repcode constants, and internal compression types.
- Depends on build configuration macros such as `ZSTD_EXCLUDE_GREEDY_BLOCK_COMPRESSOR`, `ZSTD_EXCLUDE_LAZY_BLOCK_COMPRESSOR`, `ZSTD_EXCLUDE_LAZY2_BLOCK_COMPRESSOR`, and `ZSTD_EXCLUDE_BTLAZY2_BLOCK_COMPRESSOR`.

## Integration Points

- Higher-level strategy selection can use the `ZSTD_COMPRESSBLOCK_*` macros without needing preprocessor checks at every call site.
- Dictionary preparation code uses the helper declarations to populate hash/tree/row search structures before block compression.
- `zstd_ldm.c` can select these compressors as secondary compressors through the normal block-compressor selection path.

## Risks

- The macro-to-`NULL` pattern means callers must be prepared for excluded strategies, typically by ensuring compression parameters are adjusted before selection.
- Function signatures are uniform; wrong dictionary mode selection is not type-checked and must be enforced by higher-level match-state setup.
- Constants in this header must stay synchronized with table layout assumptions in `zstd_lazy.c`.

## Test/Build Signals

- Build signals come mainly from compiling with different `ZSTD_EXCLUDE_*` combinations and ensuring missing strategies map to `NULL`.
- Link coverage should verify every declared enabled function is implemented in `zstd_lazy.c`.
- Runtime strategy-selection tests should confirm no excluded strategy is selected after parameter adjustment.
