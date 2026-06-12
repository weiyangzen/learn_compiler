# Research: sources/linux/lib/zstd/compress/zstd_preSplit.c

## Purpose

`zstd_preSplit.c` implements a heuristic for splitting full 128 KiB blocks before compression. It fingerprints regions of a block and returns a split point when the data distribution appears to change enough that separate blocks may compress better.

## Important APIs/Data Structures

- Public API: `ZSTD_splitBlock()`.
- `Fingerprint` stores a histogram-like `events[HASHTABLESIZE]` array and `nbEvents`.
- `FPStats` holds `pastEvents` and `newEvents` fingerprints in caller-provided workspace.
- Constants define the heuristic:
  - `BLOCKSIZE_MIN`
  - `THRESHOLD_PENALTY_RATE`, `THRESHOLD_BASE`, `THRESHOLD_PENALTY`
  - `HASHLENGTH`, `HASHLOG_MAX`, `HASHTABLESIZE`, `HASHMASK`, `KNUTH`
  - `CHUNKSIZE` as 8 KiB
- Generated recorder functions sample fingerprints at rates 1, 5, 11, and 43 with different hash sizes.

## Control Flow

`ZSTD_splitBlock()` asserts level 0 through 4. Level 0 calls `ZSTD_splitBlock_fromBorders()`, while levels 1 through 4 call `ZSTD_splitBlock_byChunks()` with a zero-based internal level.

`ZSTD_splitBlock_byChunks()` records an initial 8 KiB fingerprint, then scans the 128 KiB block in 8 KiB chunks. For each chunk it records `newEvents`, compares it against accumulated `pastEvents`, and returns the chunk boundary if `compareFingerprints()` reports enough distribution shift. Otherwise it merges the new events and gradually reduces the penalty.

`ZSTD_splitBlock_fromBorders()` is a cheaper heuristic. It compares byte histograms from the first and last 512-byte segments. If they are similar, it returns the full block size. If different, it fingerprints the middle 512 bytes and returns 64 KiB when the middle is balanced, 32 KiB when it resembles the end more, or 96 KiB when it resembles the beginning more.

Fingerprint comparison uses normalized event-distance: `fpDistance()` sums absolute cross-multiplied frequency differences to avoid floating-point ratios, and `compareFingerprints()` compares that deviation to a threshold derived from event counts and penalty.

## Dependencies

- Includes compiler/memory/deps/internal headers for `ZSTD_ALIGNOF`, `S64`, `ZSTD_memset`, and `ZSTD_STATIC_ASSERT`.
- Includes `hist.h` for `HIST_add()` in the fast border-based path.
- Includes `zstd_preSplit.h` for the public declaration and workspace size.
- Uses debug/assert macros available through included internal headers.

## Integration Points

- Higher-level compression can call `ZSTD_splitBlock()` before compressing a full 128 KiB block to choose an earlier block boundary.
- Workspace allocation is governed by `ZSTD_SLIPBLOCK_WORKSPACESIZE` from `zstd_preSplit.h`, and the code treats that workspace as `FPStats` plus middle fingerprint storage.
- Returned split positions are byte offsets within the input block.

## Risks

- The implementation currently asserts `blockSize == 128 << 10`; callers passing smaller blocks violate the contract.
- Workspace must be non-null, sufficiently sized, and aligned for `FPStats`.
- `ZSTD_splitBlock_fromBorders()` uses middle fingerprint storage at an offset inside the workspace; insufficient workspace would overlap state.
- Heuristic thresholds can change compression ratio and speed but are not correctness-critical if the returned split remains within block bounds.
- `BLOCKSIZE_MIN`, `HASHMASK`, and some helpers are present but not central to the current flow, so future edits should distinguish active and leftover heuristic pieces.

## Test/Build Signals

- Tests should call all levels 0 through 4 on full 128 KiB blocks and verify returned positions are valid expected boundaries.
- Inputs with uniform data should usually return the full block size, while constructed distribution shifts should return earlier split points.
- Debug builds should exercise alignment and workspace-size assertions.
- Build should validate `ZSTD_SLIPBLOCK_WORKSPACESIZE >= sizeof(FPStats)`.
