# Research: sources/linux/fs/f2fs/compress.c

## Purpose

This file implements F2FS filesystem-level compression and decompression. It manages compression backends, cluster state, compressed page allocation, read decompression completion, compressed writeback, overwrite/truncate handling, compressed-page cache support, and compression-related slab/mempool initialization.

## Important APIs/Data Structures

- Backend abstraction: `struct f2fs_compress_ops` with optional init/destroy and compress/decompress callbacks plus compression-level validation.
- Backend tables and ops for LZO, LZO-RLE, LZ4/LZ4HC, and ZSTD are compiled according to Kconfig symbols.
- Cluster helpers include `offset_in_cluster`, `cluster_idx`, `start_idx_of_cluster`, `f2fs_init_compress_ctx`, `f2fs_destroy_compress_ctx`, `f2fs_compress_ctx_add_page`, and cluster readiness/sanity helpers.
- Public paths include `f2fs_is_compress_backend_ready`, `f2fs_is_compress_level_valid`, `f2fs_write_multi_pages`, `f2fs_read_multi_pages` callers via decompression contexts, `f2fs_end_read_compressed_page`, `f2fs_decompress_end_io`, `f2fs_prepare_compress_overwrite`, `f2fs_compress_write_end`, `f2fs_truncate_partial_cluster`, cache helpers, and init/destroy functions for mempools, page-array cache, compressed inode, and compression context caches.
- IO context structs used from F2FS headers include `struct compress_ctx`, `struct decompress_io_ctx`, and `struct compress_io_ctx`.

## Control Flow

Writeback groups file pages by compression cluster. `f2fs_write_multi_pages` first checks `cluster_may_compress`; if the cluster is full, valid, compressible, and the filesystem is healthy, it compresses through `f2fs_compress_pages`. That function allocates compressed pages, vmaps raw and compressed page arrays, calls the selected backend, writes a compressed header with length/checksum/reserved fields, zeros unused tail bytes, and frees unused compressed pages. `f2fs_write_compressed_pages` then updates dnode block addresses so the first block is `COMPRESS_ADDR`, writes compressed pages out of place, handles encryption bounce pages when needed, updates compressed-block accounting, and ties writeback completion to a `compress_io_ctx`.

If compression is not possible or the compressed form is not small enough, writeback falls back to `f2fs_write_raw_pages`, which can overwrite an existing compressed cluster with normal blocks while holding operation locks.

Read completion uses `f2fs_end_read_compressed_page` to count down compressed-page reads. When the last compressed page finishes, `f2fs_decompress_cluster` prepares vmapped decompression memory, validates compressed length and optional checksum, calls the backend decompressor, releases temporary mappings, and finishes by marking raw pagecache pages uptodate or failed. Fsverity verification can be deferred to the verity workqueue before unlocking pages.

Overwrite and truncate of compressed clusters go through `prepare_compress_overwrite` and `f2fs_truncate_partial_cluster`, which read/decompress the full cluster, lock all raw pages, modify the pagecache, then rewrite or truncate as needed.

## Dependencies

The file depends on F2FS core data/node/segment helpers, Linux compression libraries, folio and writeback APIs, vm_map_ram, mempools, fscrypt, fsverity, tracepoints, and mount options such as compression cache and low-memory mode.

## Integration Points

- `Kconfig` selects which compression libraries are available; the Makefile includes this file only when F2FS compression is enabled.
- Data writeback calls `f2fs_write_multi_pages`; read IO completion calls `f2fs_end_read_compressed_page`.
- Dnode/block address manipulation integrates with F2FS allocation and segment cleaning.
- Compression cache uses a special F2FS compression inode mapping keyed by physical block address and tagged with original inode number.
- Checkpoint code invalidates borrowed meta-cache ranges for compressed files.

## Risks

- Cluster metadata invariants are strict: `COMPRESS_ADDR` must appear only at cluster starts and valid compressed blocks must be contiguous enough for the intended operations.
- Error unwinding must release locked pages, compressed pages, vmaps, encryption bounce pages, context refs, and writeback counters exactly once.
- Backend-specific length/checksum validation protects against corruption; mistakes can expose stale data or mark corrupt data uptodate.
- Compressed writeback updates block addresses before IO completion, so failure paths and writeback completion accounting are delicate.
- Low-memory behavior changes decompression allocation timing and must stay compatible with interrupt/non-task completion contexts.

## Test/Build Signals

- Build with each algorithm combination: LZO, LZO-RLE, LZ4, LZ4HC, ZSTD, and compression disabled.
- Runtime tests should cover read/write of compressed files, incompressible fallback, checksum mismatch, fscrypt and fsverity compressed files, partial truncate, overwrite of compressed clusters, GC/writeback interactions, compression cache hits/invalidations, low-memory mode, and injected IO/allocation failures.
