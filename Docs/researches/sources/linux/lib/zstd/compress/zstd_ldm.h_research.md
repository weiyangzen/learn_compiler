# Research: sources/linux/lib/zstd/compress/zstd_ldm.h

## Purpose

`zstd_ldm.h` declares the internal long distance matching interface for the zstd compressor. It describes how callers generate long-distance raw sequences, skip them when data is omitted, and combine them with normal block compressors.

## Important APIs/Data Structures

- `ZSTD_LDM_DEFAULT_WINDOW_LOG` maps the default LDM window to `ZSTD_WINDOWLOG_LIMIT_DEFAULT`.
- `ZSTD_ldm_fillHashTable()` populates LDM hash tables from a dictionary/prefix range.
- `ZSTD_ldm_generateSequences()` emits long-distance raw sequences for a source range.
- `ZSTD_ldm_blockCompress()` compresses a block using predefined raw sequences plus a secondary block compressor.
- `ZSTD_ldm_skipSequences()` and `ZSTD_ldm_skipRawSeqStoreBytes()` advance raw sequence cursors for skipped source bytes.
- `ZSTD_ldm_getTableSize()` and `ZSTD_ldm_getMaxNbSeq()` size workspace/table needs.
- `ZSTD_ldm_adjustParameters()` normalizes `ldmParams_t` against `ZSTD_compressionParameters`.
- Key data types come from `zstd_compress_internal.h`: `ldmState_t`, `ldmParams_t`, `RawSeqStore_t`, `ZSTD_MatchState_t`, `SeqStore_t`, and `ZSTD_ParamSwitch_e`.

## Control Flow

The header documents the intended LDM pipeline. Callers first update the compression window for all input, optionally prefill the LDM hash table, generate raw sequences into a sufficiently large `RawSeqStore_t`, and then call `ZSTD_ldm_blockCompress()` for block-sized slices. If some bytes are not passed to block compression, one of the skip functions must advance the raw sequence store.

## Dependencies

- Includes `zstd_compress_internal.h` for internal compression state and `linux/zstd.h` for public zstd context/size declarations.
- The implementation depends on normal block compressor selection and zstd window management, but this header only exposes the LDM-facing contract.

## Integration Points

- Higher-level compression code uses this header to enable LDM preprocessing and sequence consumption.
- Optimal parsing integration is signaled in `ZSTD_ldm_blockCompress()` documentation: for optimal strategies, LDM sequences become candidates rather than mandatory output.
- Table and sequence sizing helpers feed workspace allocation before compression begins.

## Risks

- The header states that `ZSTD_window_update()` must already have been called for the input; violating this precondition can invalidate offsets.
- `ZSTD_ldm_generateSequences()` can fail if the raw sequence store is undersized.
- `ZSTD_ldm_blockCompress()` assumes block-size source input even when raw sequences may span beyond the block.
- `ZSTD_ldm_skipSequences()` and `ZSTD_ldm_skipRawSeqStoreBytes()` are not interchangeable for the same skipped data.

## Test/Build Signals

- API-level tests should validate table size returns zero when LDM is disabled, sequence upper bounds are sufficient when enabled, and parameter adjustment produces legal hash/bucket/min-match settings.
- Integration tests should confirm generated sequences remain synchronized across block boundaries and skipped ranges.
- Build coverage should ensure the header compiles in kernel context with the included internal and public zstd types.
