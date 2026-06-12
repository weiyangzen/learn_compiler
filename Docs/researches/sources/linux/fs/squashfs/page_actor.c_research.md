# Research: sources/linux/fs/squashfs/page_actor.c

## Purpose
Implements the page-actor abstraction used by SquashFS decompressors to write output either into intermediate buffers or directly into page-cache pages.

## Important APIs/Data Structures
- `squashfs_page_actor_init()` creates a buffer-backed actor.
- `squashfs_page_actor_init_special()` creates a page-cache-backed actor.
- Direct actors track `next_index`, `returned_pages`, `last_page`, `pageaddr`, and optional `tmp_buffer`.
- Callback triplet: first page, next page, finish page.

## Control Flow
Buffer actors simply return sequential buffer pointers. Direct actors map expected page-cache pages with `kmap_local_page()`, skip missing pages by returning a temporary buffer or error pointer, and unmap the current page on the next-page or finish call. `squashfs_page_actor_free()` later reports whether all expected pages were returned.

## Dependencies
Depends on page cache mapping, local kmap APIs, decompressor `alloc_buffer` flag, and allocation helpers. The header exposes inline dispatch helpers.

## Integration Points
Used by `block.c`, `cache.c`, `decompressor.c`, `file_direct.c`, `file.c` readahead, fragment readahead, and all compression wrappers. It is the contract boundary between decompression algorithms and read targets.

## Risks
Callers must avoid sleeping between first and finish because direct actors hold local mappings. Algorithms must call finish exactly once after starting output. Missing pages are tolerated only when the algorithm can write to a temporary buffer; otherwise error pointers propagate.

## Test/Build Signals
Read tests in direct mode should cover missing readahead pages and algorithms with both `alloc_buffer=0` and `alloc_buffer=1`. Debugging symptoms include leaked local mappings, short decompression lengths, or non-uptodate pages.
