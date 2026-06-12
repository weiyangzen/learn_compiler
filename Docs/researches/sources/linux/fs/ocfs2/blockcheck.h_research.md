# Research: sources/linux/fs/ocfs2/blockcheck.h

## Purpose
This header declares OCFS2 metadata checksum/ECC interfaces and the statistics structure used by `blockcheck.c`. It separates high-level filesystem-gated metadata checking from low-level block and Hamming-code helpers.

## Important APIs and Data Structures
`struct ocfs2_blockcheck_stats` contains a spinlock, counters for checked blocks, failed checksums, recovered blocks, and an optional debugfs directory. High-level APIs are `ocfs2_compute_meta_ecc()`, `ocfs2_validate_meta_ecc()`, and their buffer-head list variants. Low-level APIs are `ocfs2_block_check_compute()`, `ocfs2_block_check_validate()`, list variants, and Hamming encode/fix helpers.

## Control Flow
Callers use high-level APIs when operating on OCFS2 metadata tied to a superblock feature flag. Lower-level callers can compute or validate raw data buffers directly and supply stats if they want counter updates. Multi-buffer APIs accept a `struct buffer_head **` plus a count and compute one logical check across the sequence.

## Dependencies
The header relies on Linux spinlocks, debugfs dentries, buffer heads, superblocks, and OCFS2's on-disk `struct ocfs2_block_check`. It is consumed by metadata I/O and structure-specific validation code.

## Integration Points
`buffer_head_io.c` and metadata validation code include this header to compute/check ECC during disk I/O. Mount or debug setup can install `ocfs2_blockcheck_stats` under debugfs to expose corruption and recovery counters.

## Risks
Callers must pass buffers in on-disk byte order and ensure any embedded check fields are excluded by zeroing. Stats updates are optional, so missing stats can hide useful runtime signals. Multi-buffer callers must keep buffer sizes and ordering stable because the Hamming bit offsets depend on sequence position.

## Test and Build Signals
Build signals are successful compilation of files that include blockcheck declarations with OCFS2 metadata types available. Runtime signals include metadata ECC being disabled cleanly when the feature flag is absent, successful debugfs counter installation/removal, and correct checksum behavior for both single-buffer and multi-buffer metadata.
