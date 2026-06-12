# Research: sources/linux/fs/btrfs/compression.c

## Purpose

`compression.c` implements Btrfs' common compression orchestration: compressed read/write bio setup, compressed folio caching, algorithm workspace lifetime, inline and bio decompression dispatch, compression-level parsing, and the sampling heuristic that decides whether a file range is worth compressing. It is the glue layer between generic Btrfs IO state (`btrfs_bio`, ordered extents, extent maps, page cache folios) and the concrete zlib, lzo, and zstd backends declared in `compression.h`.

## Important APIs/Data Structures

- `btrfs_compress_type2str()` and `btrfs_compress_is_valid_type()` translate and validate the supported algorithm names: none, zlib, lzo, and zstd.
- `alloc_compressed_bio()` allocates a `compressed_bio` from `btrfs_compressed_bioset` and initializes the embedded `btrfs_bio`.
- `btrfs_alloc_compr_folio()` and `btrfs_free_compr_folio()` provide a small global cache of order-0 compressed-data folios, backed by `compr_pool` and drained by a shrinker.
- `btrfs_submit_compressed_write()` submits an already-populated compressed write bio for an ordered extent.
- `btrfs_alloc_compressed_write()` creates an encoded-write compressed bio that the caller must populate.
- `btrfs_submit_compressed_read()` allocates compressed-data folios, submits the disk read, and arranges decompression back into the original bio.
- `btrfs_compress_bio()` compresses page-cache contents into a `compressed_bio`, using an algorithm workspace and freeing the bio on failure.
- `btrfs_decompress()` handles small inline extent decompression into one destination folio.
- `btrfs_decompress_buf2page()` copies decompressed backend output into the requested original bio vectors.
- `btrfs_alloc_compress_wsm()` and `btrfs_free_compress_wsm()` allocate per-filesystem workspace managers for heuristic, zlib, lzo, and zstd.
- `btrfs_init_compress()` and `btrfs_exit_compress()` manage the global compressed bioset and compressed folio shrinker.
- `btrfs_compress_heuristic()` samples page-cache data and returns nonzero when compression should proceed.

Key local structures are `struct btrfs_compr_pool`, `struct heuristic_ws`, and `struct bucket_item`. The file also relies on `struct compressed_bio` and `struct workspace_manager` from `compression.h`.

## Control Flow

Compressed writes usually enter through `btrfs_compress_bio()`. The function allocates a `compressed_bio`, records the file range and algorithm, clamps/defaults the compression level, obtains a backend workspace, calls the selected backend compressor, returns the workspace, and either returns the populated bio or cleans it up and returns an error. Submission is completed by `btrfs_submit_compressed_write()`, which attaches ordered extent and disk-sector state before calling `btrfs_submit_bbio()`. Completion runs through `end_bbio_compressed_write()`, finishing the ordered extent, optionally clearing page-cache writeback, and returning compressed folios to the pool.

Compressed reads enter through `btrfs_submit_compressed_read()`. It looks up the compressed extent map for the requested file offset, allocates a side `compressed_bio`, allocates enough compressed folios for the on-disk compressed length, optionally extends the original bio with readahead pages from the same compressed extent, and submits the side bio. `end_bbio_compressed_read()` calls `btrfs_decompress_bio()` on successful disk IO, completes the original bio, frees compressed folios, and drops the side bio.

Workspace flow is intentionally non-failing for generic managers. `btrfs_get_workspace()` first reuses an idle workspace, then allocates while the total count is below `num_online_cpus()`, otherwise waits. If allocation fails it decrements the count and retries, relying on preallocated workspaces for eventual progress. Zstd has custom get/put/manager hooks; zlib has a custom get hook but uses the generic put path.

The heuristic path obtains the type-0 workspace, samples up to a 128 KiB range at fixed intervals, checks repeated half-sample patterns, byte-set size, core byte-set size, and approximate Shannon entropy, then returns a reason code for likely compressibility or zero to skip compression.

## Dependencies

Direct includes show dependencies on kernel bio, filemap, highmem, writeback, PSI, slab, NOFS allocation, log2, and shrinker APIs. Btrfs-local dependencies include `misc.h`, `ctree.h`, `fs.h`, `btrfs_inode.h`, `bio.h`, `ordered-data.h`, `compression.h`, `extent_io.h`, `extent_map.h`, `subpage.h`, `messages.h`, and `super.h`.

The implementation calls backend symbols declared in `compression.h`: `zlib_*`, `lzo_*`, and `zstd_*` compressor/decompressor/workspace functions. It also depends on extent maps for compressed extent metadata, ordered extents for write completion, Btrfs folio helpers for page-cache state, and `btrfs_submit_bbio()` for actual IO submission.

## Integration Points

- File writeback and encoded-write paths use `btrfs_compress_bio()`, `btrfs_alloc_compressed_write()`, and `btrfs_submit_compressed_write()`.
- Read paths use `btrfs_submit_compressed_read()` when an extent map indicates compressed data.
- Inline extent readers use `btrfs_decompress()`.
- Backend decompressors stream output through `btrfs_decompress_buf2page()` to satisfy only the original requested bio bytes.
- Mount or ioctl option parsing can use `btrfs_compress_type2str()`, `btrfs_compress_is_valid_type()`, `btrfs_compress_level_valid()`, and `btrfs_compress_str2level()`.
- Defrag integrates with this file through compression level validation and compression constants when forced compression is requested.

## Risks

- Several impossible algorithm-type cases call `BUG()`, so upstream validation is critical.
- `btrfs_get_workspace()` waits rather than returning allocation errors; if initial preallocation fails and memory pressure remains severe, progress depends on eventually allocating at least one workspace.
- Compressed read readahead is deliberately limited or disabled for subpage and block-size-greater-than-page-size cases, so behavior differs across sector/page-size configurations.
- `heuristic_collect_sample()` assumes page-cache pages are present for the sampled range; callers must satisfy that precondition before using the heuristic.
- The folio cache only caches order-0 folios; block sizes larger than page size bypass the cache and may have different allocation pressure.
- `btrfs_decompress_buf2page()` advances the original bio iterator as it copies; backend callers must treat that iterator mutation as part of the decompression contract.

## Test/Build Signals

- Build coverage requires `compression.h` backend prototypes to match the zlib/lzo/zstd implementations and `struct compressed_bio` layout to fit `bioset_init()`'s embedded offset.
- Init failure paths are visible through `btrfs_init_compress()` returning `-ENOMEM` for bioset or shrinker allocation failure.
- Runtime assertions cover compressed write alignment, encoded-write expectations, compressed read extent-map state, inline decompression destination bounds, and folio reference counts.
- Error signals include original bio completion with `errno_to_blk_status(ret)` on read setup/decompression failure and page-cache mapping errors on compressed writeback completion.
- Useful behavioral tests would exercise compressed read/write completion, readahead attachment, workspace pressure/reuse, level parsing and clamping, inline decompression, and heuristic decisions on text-like, repeated, random, and high-entropy data.
