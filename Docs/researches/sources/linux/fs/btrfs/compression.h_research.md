# Research: sources/linux/fs/btrfs/compression.h

## Purpose

`compression.h` defines the public compression contract for Btrfs. It exposes compressed extent size limits, the `compressed_bio` wrapper used by compressed read/write IO, workspace manager structures, compression-level metadata, shared compression/decompression entry points, and backend hooks for zlib, lzo, and zstd.

## Important APIs/Data Structures

- `BTRFS_MAX_COMPRESSED` and `BTRFS_MAX_UNCOMPRESSED` cap on-disk compressed data and uncompressed input at 128 KiB.
- `BTRFS_MAX_COMPRESSED_PAGES` derives the maximum compressed bio vector count from the 128 KiB cap and `PAGE_SIZE`.
- `BTRFS_COMPRESSION_CHUNK_SIZE` defines a 512 KiB maximum worker chunk.
- `BTRFS_ZLIB_DEFAULT_LEVEL` sets zlib's default to level 3.
- `struct compressed_bio` embeds `struct btrfs_bio` last and adds file offset, logical length, compression type, writeback behavior, and original read bio linkage.
- `cb_to_fs_info()` derives the filesystem from the embedded bio inode.
- `btrfs_calc_input_length()` computes how much input remains in a folio for a range.
- `struct workspace_manager` tracks idle workspaces, free and total counts, a spinlock, and a wait queue.
- `struct btrfs_compress_levels` describes min, max, and default levels for an algorithm.
- `cleanup_compressed_bio()` frees every compressed folio attached to a bio and drops the bio reference.

The primary public APIs are workspace setup/teardown, compression subsystem init/exit, type and level helpers, compressed bio allocation/submission, read decompression, heuristic decision, and backend declarations.

## Control Flow

The header divides responsibilities into three layers. The common Btrfs layer exports `btrfs_compress_bio()`, `btrfs_submit_compressed_read()`, `btrfs_submit_compressed_write()`, and `btrfs_decompress()`. The workspace layer exports `btrfs_alloc_compress_wsm()`, `btrfs_free_compress_wsm()`, `btrfs_get_workspace()`, and `btrfs_put_workspace()`. The backend layer provides algorithm-specific compress, decompress, allocation, free, and workspace-get hooks.

`struct compressed_bio` is designed so callers can treat its tail as a regular `btrfs_bio` while completion code can recover the outer structure with `container_of()` in `compression.c`. Read flow uses `orig_bbio` to copy decompressed bytes back to the caller's bio, while write flow uses `writeback` to decide whether page-cache writeback state must be cleared.

## Dependencies

The header includes kernel size, mm, list, workqueue, wait, and pagemap definitions, plus Btrfs `bio.h`, `fs.h`, and `btrfs_inode.h`. It forward-declares several structures but intentionally includes enough Btrfs definitions for inline helpers to reach `cb->bbio.inode->root->fs_info`.

Backend declarations connect this header to the separate zlib, lzo, and zstd implementation files. The constants also couple compression decisions to defrag and extent-map behavior in other Btrfs code.

## Integration Points

- `compression.c` implements most common declarations from this header.
- zlib, lzo, and zstd source files implement the backend hooks declared here and provide the external `btrfs_*_compress` level descriptors.
- Defrag uses `btrfs_compress_level_valid()` and compression constants when a defrag range requests compression.
- Read and write paths in the filesystem use `struct compressed_bio` to carry compressed IO through the normal Btrfs bio layer.
- Inline helpers are available to any compilation unit that needs to convert compressed-bio state to filesystem state or calculate folio input spans.

## Risks

- `compressed_bio` requires `bbio` to remain the final field because allocation and cleanup assume the embedded bio layout.
- `BTRFS_MAX_COMPRESSED_PAGES` depends on `BTRFS_MAX_COMPRESSED` being page-aligned, guarded by `static_assert`.
- `btrfs_calc_input_length()` asserts that `cur` is inside the folio; callers must not pass arbitrary offsets.
- Workspace manager fields are low-level synchronization state. Callers must pair get/put operations and use the correct backend path, especially for zstd's custom manager.
- The type-0 workspace manager is reserved for heuristics even though type 0 also means `BTRFS_COMPRESS_NONE`; code using type indexes must preserve that convention.

## Test/Build Signals

- Compile-time signals include the page-alignment `static_assert` and backend prototype matching.
- Runtime assertions in inline helpers catch invalid folio range calculations.
- Link coverage requires all declared backend symbols and exported level descriptors to be present.
- Practical tests should cover `cleanup_compressed_bio()` ownership, workspace manager allocation/free pairing, algorithm-level validation, and compressed read/write behavior through the public APIs.
