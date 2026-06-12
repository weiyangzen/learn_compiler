# Research: sources/linux/fs/squashfs/block.c

## Purpose
Implements low-level reading of SquashFS metadata and data blocks from the block device, including device-block alignment, optional compressed-page caching, decompression dispatch, and direct copying of uncompressed blocks.

## Important APIs/Data Structures
- `squashfs_read_data()` is the exported read/decompress entry point used by cache, table, file, and decompressor setup code.
- `squashfs_bio_read()` builds page-backed BIOs over aligned device ranges.
- `copy_bio_to_actor()` copies uncompressed BIO bytes into a `squashfs_page_actor`.
- `squashfs_bio_read_cached()` optionally populates `msblk->cache_mapping` when device block size equals page size.

## Control Flow
For data blocks, `squashfs_read_data()` receives an encoded length, extracts compressed status and size, validates bounds against `msblk->bytes_used`, reads the bytes through `squashfs_bio_read()`, and either calls `thread_ops->decompress()` or copies bytes directly. For metadata blocks, it first reads the two-byte metadata header, derives size/compression, advances the index, and then follows the same read path.

## Dependencies
Includes block, bio, page cache, and SquashFS headers. It depends on `squashfs_sb_info` for block-device sizing, decompressor stream/thread ops, cache mapping, and filesystem size. It depends on `page_actor` callbacks to abstract the decompression target.

## Integration Points
Called by `cache.c` for metadata, fragment, data cache entries, and table reads; by `decompressor.c` for compressor options; and by `file_direct.c`/`file.c` readahead for data blocks. Its error behavior feeds mount-time table parsing and normal file I/O.

## Risks
Malformed sizes, offsets, or `bytes_used` can cause `-EIO`; the function explicitly guards against out-of-image reads and overlarge output lengths. BIO page caching has ownership and lock-state complexity, especially for partial head/tail pages. If `msblk->stream` is absent for compressed data, reads fail. `panic_on_errors` can escalate read failures to kernel panic.

## Test/Build Signals
Builds depend on BIO and folio APIs. Runtime validation should mount images with compressed and uncompressed metadata/data, exercise page-size device-block cache behavior, and verify corruption cases produce `SQUASHFS error: Failed to read block` rather than unsafe reads.
