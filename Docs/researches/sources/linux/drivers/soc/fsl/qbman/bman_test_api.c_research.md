# Research: sources/linux/drivers/soc/fsl/qbman/bman_test_api.c

## Purpose
Implements the high-level BMan API self-test by allocating a pool, releasing generated buffers, acquiring them back, and confirming the returned set.

## Important APIs/Data Structures
Uses `NUM_BUFS`, `LOOPS`, `bufs_in`, `bufs_out`, and `pool`. Helper functions initialize deterministic buffer tokens, compare tokens with revision-specific masking, and confirm one-to-one matches.

## Control Flow
`bman_test_api()` initializes buffers, creates a BMan pool, repeatedly releases buffers in batches up to eight, acquires them back in batches up to eight, verifies all buffers were returned exactly once, loops three times, frees the pool, and logs completion. Failure paths log critical messages and warn.

## Dependencies
Depends on exported BMan APIs from `bman.c`, BMan revision state, and `bm_buffer_*` helpers from public BMan headers.

## Integration Points
Called by `bman_test.c` when `CONFIG_FSL_BMAN_TEST_API` is enabled.

## Risks
The test uses synthetic buffer addresses and accounts for BMan 2.0/2.1 only preserving low 40 bits. Running on active systems consumes a BPID and exercises hardware rings.

## Test/Build Signals
Expected logs include start and finished messages with no critical release/acquire failures and no mismatch warnings.
