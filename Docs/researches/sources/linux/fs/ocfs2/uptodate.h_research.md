# Research: sources/linux/fs/ocfs2/uptodate.h

## Purpose
This header declares OCFS2's cluster-aware metadata uptodate cache interface and the callback table that lets different metadata owners supply locking and identity operations.

## Important APIs and Data Structures
`struct ocfs2_caching_operations` contains callbacks for owner identification, superblock lookup, non-sleeping cache locking/unlocking, and sleeping I/O locking/unlocking. Declared APIs cover slab lifecycle, per-owner cache lifecycle, owner and I/O lock helpers, buffer validity checks, insertion of existing or newly allocated buffers, removal of single buffers, removal of xattr cluster ranges, and read-ahead state checks.

## Control Flow
An owner initializes its `struct ocfs2_caching_info` with `ocfs2_metadata_cache_init()` and a callback table. I/O paths use the I/O lock helpers to serialize disk submissions and cache insertions, call `ocfs2_buffer_uptodate()` before trusting a buffer, set buffers uptodate after successful reads or allocation, and remove entries when metadata is invalidated. Teardown calls purge or exit to discard cached block hints.

## Dependencies
The header depends on `struct ocfs2_caching_info`, `struct super_block`, and `struct buffer_head` declarations from OCFS2 and Linux filesystem headers. Implementations require owner-provided locks that match the documented sleeping and non-sleeping constraints.

## Integration Points
Inode metadata caches, xattr metadata paths, buffer-head I/O, DLM invalidation, suballocation, and inode teardown all use this interface to make local buffer-head state safe in a clustered filesystem. The callbacks allow the cache implementation to be reused without embedding inode-specific lock details.

## Risks
The callback contract is critical: cache locks must not sleep, while I/O locks may sleep. Calling buffer state functions without the expected higher-level locks can cause stale reads or duplicate inserts. `ocfs2_buffer_uptodate()` returning true is still scoped to the cache and journal rules, not a replacement for cluster lock ownership.

## Test and Build Signals
Build signals include all caching owners providing a complete `ocfs2_caching_operations` table. Runtime signals include correct cache initialization in inode allocation, purge on invalidation, successful read-ahead detection, and no leaks from `exit_ocfs2_uptodate_cache()` after all per-owner caches have exited.
