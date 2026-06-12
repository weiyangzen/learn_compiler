# Research: sources/linux/fs/xfs/scrub/xfile.c

## Purpose
`xfile.c` implements XFS scrub's private temporary-file abstraction for large staging data. It backs scrub and repair data structures with an unlinked tmpfs/shmem file so data can live in the page cache and be reclaimed or swapped without exposing a user-visible file descriptor.

## Important APIs/Data Structures
- `struct xfile` is a thin wrapper around `struct file *`, declared in `xfile.h`.
- `xfile_create` allocates the wrapper, creates a kernel shmem file with `shmem_kernel_file_setup`, assigns a dedicated inode lock class, and forces `GFP_KERNEL` page-cache allocation to avoid highmem pages.
- `xfile_destroy` restores the inode lock class, drops the file reference with `fput`, and frees the wrapper.
- `xfile_load` and `xfile_store` copy arbitrary bytes between caller buffers and shmem folios; holes read back as zeroes.
- `xfile_seek_data` exposes `SEEK_DATA` through `vfs_llseek`.
- `xfile_get_folio` and `xfile_put_folio` give callers direct locked-folio access for objects that fit within one folio.
- `xfile_discard` truncates a byte range from the shmem backing store.

## Control Flow
Creation allocates the wrapper, creates the shmem file at the requested size, adjusts lockdep classing, changes the mapping GFP mask, emits tracepoints, and returns the handle. Load and store both validate `MAX_RW_COUNT` and `s_maxbytes`, enter `memalloc_nofs_save`, loop folio-by-folio through `shmem_get_folio`, copy data, handle writeback errors, unlock/put folios, and translate any short copy to `-ENOMEM`. `xfile_get_folio` optionally extends `i_size` for allocation, fetches a folio using `SGP_CACHE` or `SGP_READ`, rejects ranges that cross the folio boundary, checks mapping writeback errors, and marks newly allocated folios dirty so reclaim does not drop the data before `xfile_put_folio`.

## Dependencies
The file depends on XFS scrub headers, tracepoints, `xfarray` users, Linux shmem/tmpfs internals, folio APIs, `filemap_check_wb_err`, VFS seek semantics, and NOFS memory allocation state. It assumes tmpfs support through `CONFIG_TMPFS` behavior.

## Integration Points
This abstraction is consumed by online scrub/repair helpers that need indexable temporary storage. It integrates with tracepoints for observability and with shmem page cache operations for allocation, copy, seek, and discard. The lock class separation prevents lockdep from conflating private scrub xfiles with normal user-facing tmpfs inodes.

## Risks
Callers must provide their own concurrency control; the code deliberately does not take standard VFS freezer or inode locks. Direct folio access is limited to objects within one folio, so caller range calculations must be exact. Errors and short I/O are intentionally collapsed to memory-allocation style failures, which can hide the lower-level cause. This source contains an apparent stray closing brace after the `xfile_store` loop, which is a build-risk signal in this snapshot.

## Test/Build Signals
Useful coverage includes creating/destroying xfiles, sparse load returning zeroes, store then load across page and folio boundaries, `xfile_get_folio` with and without `XFILE_ALLOC`, discard followed by zero reads, and simulated shmem writeback errors. Build signals should include lockdep-enabled builds and a normal compile of this file because the visible extra brace would be caught immediately by the compiler.
