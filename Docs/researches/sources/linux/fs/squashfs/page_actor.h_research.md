# Research: sources/linux/fs/squashfs/page_actor.h

## Purpose
Declares the SquashFS page actor structure and inline helpers that hide whether decompression output targets plain buffers or page-cache pages.

## Important APIs/Data Structures
- `struct squashfs_page_actor` stores buffer/page arrays, current mapping, temporary buffer, callback pointers, counters, and output length.
- `squashfs_page_actor_init()` and `squashfs_page_actor_init_special()` are implemented in `page_actor.c`.
- `squashfs_first_page()`, `squashfs_next_page()`, and `squashfs_finish_page()` dispatch through callbacks.
- `squashfs_actor_nobuff()` disables fallback temporary-buffer use.

## Control Flow
The header provides inline wrappers and free logic. `squashfs_page_actor_free()` frees actor memory and returns the last page only if all expected pages were consumed; otherwise it returns `ERR_PTR(-EIO)`.

## Dependencies
Depends on kernel page types and `pgoff_t`. Users include decompressor wrappers, block readers, caches, and file read paths.

## Integration Points
Compression wrappers interact only with this interface rather than page cache internals. `block.c` uses `squashfs_actor_nobuff()` for uncompressed copying so missing pages are treated as absent rather than buffered.

## Risks
Because the structure exposes fields, callers and implementation must preserve invariants such as `next_page`, `returned_pages`, and `pageaddr`. Misuse can report success despite missing pages or leak temporary buffers.

## Test/Build Signals
Compile-time signals are broad because many files include this header. Runtime signals are correct page uptodate status and exact decompressed byte counts in both cache and direct read configurations.
