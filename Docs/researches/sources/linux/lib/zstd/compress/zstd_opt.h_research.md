# Research: sources/linux/lib/zstd/compress/zstd_opt.h

## Purpose

`zstd_opt.h` declares the optimal-parser block compressor interface for zstd's binary-tree strategies. It exposes dictionary-loading tree updates and block compressor entry points for btopt, btultra, and btultra2.

## Important APIs/Data Structures

- `ZSTD_updateTree()` updates the binary tree match finder for dictionary or prefix content.
- btopt entry points:
  - `ZSTD_compressBlock_btopt()`
  - `ZSTD_compressBlock_btopt_dictMatchState()`
  - `ZSTD_compressBlock_btopt_extDict()`
- btultra entry points:
  - `ZSTD_compressBlock_btultra()`
  - `ZSTD_compressBlock_btultra_dictMatchState()`
  - `ZSTD_compressBlock_btultra_extDict()`
  - `ZSTD_compressBlock_btultra2()`
- `ZSTD_COMPRESSBLOCK_*` macros map enabled functions to symbols or excluded strategies to `NULL`.
- All compressor signatures use `ZSTD_MatchState_t*`, `SeqStore_t*`, `rep[ZSTD_REP_NUM]`, source pointer, and source size.

## Control Flow

The header has no implementation logic. Its preprocessor branches expose only the functions available under the configured feature set. The declarations map directly to the generic optimal parser implementation in `zstd_opt.c`, with wrapper functions selecting opt level and dictionary mode.

## Dependencies

- Includes `zstd_compress_internal.h` for internal compression types and constants.
- Depends on `ZSTD_EXCLUDE_BTLAZY2_BLOCK_COMPRESSOR`, `ZSTD_EXCLUDE_BTOPT_BLOCK_COMPRESSOR`, and `ZSTD_EXCLUDE_BTULTRA_BLOCK_COMPRESSOR` to control symbol visibility and macro aliases.

## Integration Points

- Higher-level block compressor selection uses the `ZSTD_COMPRESSBLOCK_BTOPT`, `ZSTD_COMPRESSBLOCK_BTULTRA`, and related macros.
- Dictionary loading paths use `ZSTD_updateTree()` when binary-tree strategies need preloaded match state.
- The note on btultra2 documents that it is first-block/no-dictionary oriented and has no extDict or dictMatchState variants.

## Risks

- Callers must not select a `NULL` compressor macro when a strategy is excluded.
- btultra2's absence for dictionary modes is intentional; adding such a path would require implementation changes beyond the header.
- `ZSTD_updateTree()` is only declared when at least one dependent compressor family is enabled.

## Test/Build Signals

- Build matrix checks should verify macro aliases resolve correctly under each feature-exclusion combination.
- Link checks should ensure enabled declarations are implemented in `zstd_opt.c`.
- Strategy-selection tests should reject excluded or unsupported variants before call time.
