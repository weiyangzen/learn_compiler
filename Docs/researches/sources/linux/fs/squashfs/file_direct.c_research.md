# Research: sources/linux/fs/squashfs/file_direct.c

## Purpose
Provides the direct file-block read implementation selected by `CONFIG_SQUASHFS_FILE_DIRECT`. It decompresses compressed data blocks directly into page-cache pages through `page_actor`.

## Important APIs/Data Structures
- `squashfs_readpage_block()` is the configured read hook called by `file.c`.
- Uses `squashfs_page_actor_init_special()` to map a set of target pages during decompression.
- Handles page arrays spanning one SquashFS block and tracks the caller's target folio separately.

## Control Flow
The function computes all page indexes covered by the SquashFS block, grabs non-target pages when available, skips already-uptodate pages, creates a direct page actor, and calls `squashfs_read_data()`. On success it zero-fills trailing bytes on the final file page, marks pages uptodate, unlocks, and releases them. On failure it unlocks non-target pages and leaves the target folio for the caller to handle.

## Dependencies
Depends on page-cache APIs, `page_actor`, `squashfs_read_data()`, and private inode block-size information. Algorithms with `alloc_buffer` may receive temporary buffers for missing pages.

## Integration Points
Linked instead of `file_cache.c`. `file.c` calls the same symbol for normal data blocks, while readahead also uses direct `squashfs_read_data()` with a special actor.

## Risks
Page ownership and unlock/put behavior are delicate, especially when some pages are missing or already uptodate. The actor must report exactly the expected byte count and a valid last page. Errors must not leave grabbed pages locked.

## Test/Build Signals
A build with `CONFIG_SQUASHFS_FILE_DIRECT` must link this file only. Runtime tests should read multi-page blocks, EOF partial blocks, and concurrent reads to pages within the same SquashFS block.
