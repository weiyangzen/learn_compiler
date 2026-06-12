# Research: sources/linux/fs/verity/verify.c

## Purpose
`verify.c` verifies file data read from fs-verity files against their Merkle trees. It supports synchronous folio verification, bio completion verification for block filesystems, hash readahead, and asynchronous verification workqueue scheduling.

## Important APIs/data structures
Exported APIs include `fsverity_readahead()`, `fsverity_verify_blocks()`, `fsverity_verify_bio()`, `fsverity_enqueue_verify_work()`, and `fsverity_init_workqueue()`. Internal state uses `struct fsverity_pending_block` and `struct fsverity_verification_context`. Verification consumes `struct fsverity_info`, `struct merkle_tree_params`, root hashes, and optional `hash_block_verified` bitmaps.

## Control flow
`fsverity_readahead()` calculates which Merkle tree pages cover a range of data pages and asks the filesystem to prefetch them. Data verification queues one or two aligned data blocks, hashes them with scalar hashing or optimized two-way SHA-256, then calls `verify_data_block()` for each. `verify_data_block()` ascends from the data block through Merkle tree levels until it reaches the root or an already-verified hash block, then descends verifying each saved hash block and finally compares the data block hash. Verified hash blocks are marked with `PG_checked` or the bitmap. Folio and bio entry points build this context and convert failures to false or `BLK_STS_IOERR`.

## Dependencies
The file depends on filesystem `read_merkle_tree_page` and `readahead_merkle_tree` operations, page/folio mapping APIs, bio iteration when `CONFIG_BLOCK` is enabled, SHA helpers including optional `sha256_finup_2x`, workqueues, memory barriers, and fs-verity tracepoints.

## Integration points
Filesystems call `fsverity_verify_blocks()` from read paths that fill pagecache folios and `fsverity_verify_bio()` from bio completion paths. `open.c` supplies the cached `fsverity_info`; `pagecache.c` may supply generic Merkle page reads; `read_metadata.c` shares the same Merkle storage operations.

## Risks
Merkle traversal and cache marking are security-critical: incorrect index calculations or stale verified bits could accept corrupted data. The code handles sub-page Merkle tree blocks with a bitmap and uses `PG_checked` as an eviction-generation indicator, requiring memory barriers for correctness. Data fully past EOF must be verified as zero because mmap can expose the page spanning EOF. All verified ranges must be aligned to the Merkle block size. Concurrent verification may redundantly verify blocks but must not mark untrusted data as trusted.

## Test/build signals
Tests should cover successful reads, corruption of data blocks, corruption of Merkle blocks at multiple levels, EOF zeroing, sub-page and page-sized Merkle blocks, repeated reads using verified hash blocks, page eviction and re-instantiation, bio verification failures, and readahead. Build coverage should include `CONFIG_BLOCK` enabled and disabled.
