# Research: sources/linux/fs/ocfs2/buffer_head_io.c

## Purpose
This file implements synchronous buffer-head I/O helpers for OCFS2 metadata. It centralizes block reads, writes, clustered uptodate-cache interaction, optional validation of freshly read metadata, readahead handling, and special superblock/backup-super writes with metadata ECC.

## Important APIs and Data Structures
Public functions are `ocfs2_write_block()`, `ocfs2_read_blocks_sync()`, `ocfs2_read_blocks()`, and `ocfs2_write_super_or_backup()`. A private OCFS2 buffer-state bit, `BH_NeedsValidate`, marks buffers that require validation after disk read completion. The helpers operate on `struct ocfs2_super`, `struct ocfs2_caching_info`, and arrays of `struct buffer_head *`.

## Control Flow
`ocfs2_write_block()` rejects hard-readonly filesystems, locks the metadata cache I/O path, marks the buffer uptodate, clears dirty state, submits a synchronous write, waits, and records the buffer in the OCFS2 metadata uptodate cache on success. `ocfs2_read_blocks_sync()` is a simpler synchronous reader that allocates missing buffer heads, skips JBD-owned buffers, rejects dirty synchronous reads, submits reads, waits in reverse order, and unwinds allocated buffers on failure.

`ocfs2_read_blocks()` validates arguments, locks the metadata cache, decides per buffer whether to trust the clustered uptodate cache or force disk I/O, handles readahead in-flight cases, marks buffers for validation when needed, submits reads, waits unless this is readahead, calls the caller's validate callback for fresh reads, and updates OCFS2's metadata uptodate cache. `ocfs2_write_super_or_backup()` checks the block number is the primary or backup superblock, computes metadata ECC into the dinode check field, and writes without journal collaboration.

## Dependencies
The file depends on Linux buffer-head I/O, block submission, and end-buffer sync callbacks. OCFS2 dependencies include the metadata uptodate cache, superblock readonly/emergency state, backup-super block-number calculation, metadata ECC from `blockcheck.c`, inode/journal definitions, and trace/masklog instrumentation.

## Integration Points
Metadata readers across OCFS2 call `ocfs2_read_blocks()` with structure-specific validation callbacks. Recovery and system-file updates can use `ocfs2_write_block()` for non-journaled metadata writes. Superblock update paths call `ocfs2_write_super_or_backup()` to handle primary and backup superblocks outside normal inode-cache locking.

## Risks
Read callers must supply either all-null or all-preallocated `bhs[]` arrays so failure cleanup matches ownership. Dirty or JBD-owned buffers are intentionally skipped in several paths, so validation and cache state must be interpreted carefully. Readahead sets clustered uptodate state even before completion, relying on later synchronized readers to handle validation and errors. Superblock writes BUG on unexpected block numbers.

## Test and Build Signals
Build coverage requires buffer-head and OCFS2 metadata-cache APIs. Runtime signals include successful metadata reads with validation callbacks, readahead followed by cached reads, I/O error cleanup without buffer leaks, hard-readonly write rejection, and superblock/backup writes that produce valid metadata ECC.
