# Research: sources/linux/lib/zstd/compress/zstd_ldm.c

## Purpose

`zstd_ldm.c` implements long distance matching (LDM) for zstd compression. It finds long-range matches using content-defined split points, records them as raw sequences, and either injects those sequences into normal block compression or exposes them as candidates for the optimal parser.

## Important APIs/Data Structures

- Public APIs:
  - `ZSTD_ldm_adjustParameters()`
  - `ZSTD_ldm_getTableSize()`
  - `ZSTD_ldm_getMaxNbSeq()`
  - `ZSTD_ldm_fillHashTable()`
  - `ZSTD_ldm_generateSequences()`
  - `ZSTD_ldm_skipSequences()`
  - `ZSTD_ldm_skipRawSeqStoreBytes()`
  - `ZSTD_ldm_blockCompress()`
- `ldmRollingHashState_t` holds the gear rolling hash value and stop mask.
- `ldmState_t` supplies `hashTable`, `bucketOffsets`, `splitIndices`, `matchCandidates`, and a `window`.
- `ldmEntry_t` stores a match offset and checksum.
- `RawSeqStore_t` stores `rawSeq` items and cursor state (`size`, `capacity`, `pos`, `posInSequence`).
- `ldmParams_t` controls enablement, window log, hash log, hash rate, minimum match length, and bucket size.

## Control Flow

Parameter setup begins in `ZSTD_ldm_adjustParameters()`, which derives unset LDM parameters from compression parameters and clamps bucket size to the hash-log range.

`ZSTD_ldm_fillHashTable()` initializes the gear hash, feeds input to find split points, hashes `minMatchLength` bytes at each eligible split with `xxh64()`, and inserts `(offset, checksum)` entries into circular hash buckets.

`ZSTD_ldm_generateSequences()` processes very large inputs in 1 MiB chunks. For each chunk it performs window overflow correction if necessary, enforces maximum distance, calls `ZSTD_ldm_generateSequences_internal()`, and rolls leftover literal length into the next generated sequence.

`ZSTD_ldm_generateSequences_internal()` resets the rolling hash over the initial minimum-match window, gathers batches of split points, prefetches candidate buckets, scans each bucket for matching checksums, validates forward and backward matches across prefix or extDict segments, stores the best raw sequence, and skips overlapping repetitive regions by resetting the gear hash at the new anchor.

`ZSTD_ldm_blockCompress()` consumes raw sequences for one block. For optimal strategies (`strategy >= ZSTD_btopt`), it installs the raw sequence store on `ms->ldmSeqStore` and lets the optimal parser decide whether to use LDM candidates. For lower strategies, it compresses literal gaps with a selected secondary block compressor, then emits the LDM match with `ZSTD_storeSeq()` and updates repcodes.

Skip helpers mutate `RawSeqStore_t` cursors so data not sent to `ZSTD_ldm_blockCompress()` remains synchronized with generated raw sequences.

## Dependencies

- Includes `zstd_ldm.h`, debug helpers, `linux/xxhash.h`, `zstd_fast.h`, `zstd_double_fast.h`, and `zstd_ldm_geartab.h`.
- Uses window helpers such as `ZSTD_window_update()` by contract, `ZSTD_window_needOverflowCorrection()`, `ZSTD_window_correctOverflow()`, and `ZSTD_window_enforceMaxDist()`.
- Uses match helpers `ZSTD_count()`, `ZSTD_count_2segments()`, `ZSTD_selectBlockCompressor()`, and `ZSTD_storeSeq()`.
- Fast and double-fast table filling is delegated to `ZSTD_fillHashTable()` and `ZSTD_fillDoubleHashTable()` for low strategies.

## Integration Points

- LDM preprocessing is run before block compression to populate a raw sequence store.
- Normal block compression calls `ZSTD_ldm_blockCompress()` when LDM is active, interleaving predefined long matches with standard local matching.
- `zstd_opt.c` consumes `ms->ldmSeqStore` as optional match candidates instead of force-emitting them.
- The gear table in `zstd_ldm_geartab.h` is essential to content-defined split selection.

## Risks

- Raw sequence storage exhaustion returns `ERROR(dstSize_tooSmall)` from generation, so capacity must be sized with `ZSTD_ldm_getMaxNbSeq()`.
- Window overflow correction must also reduce LDM table offsets; stale offsets would produce invalid long-distance references.
- Sequence splitting across block boundaries is subtle, especially when a raw match becomes shorter than `minMatch`.
- Gear split rate and hash parameters affect both compression ratio and CPU cost.
- ExtDict backward matching spans two segments and depends on correct low/dict/prefix bounds.

## Test/Build Signals

- Tests should cover LDM disabled/enabled, small inputs below minimum match, highly repetitive input, long-distance repeated chunks, extDict windows, and very large chunked inputs.
- Round-trip compression/decompression should be combined with sequence-store cursor checks after skipping and block splitting.
- Build should cover configurations with and without double-fast support, since `ZSTD_ldm_fillFastTables()` has a gated dfast path.
- Debug builds validate many window and sequence-store invariants with assertions.
