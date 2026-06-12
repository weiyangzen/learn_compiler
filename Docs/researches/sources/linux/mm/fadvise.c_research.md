# Research: sources/linux/mm/fadvise.c

## Purpose

`fadvise.c` implements generic and syscall-facing POSIX file access advice handling. It updates file readahead/random-access mode state, initiates readahead for `WILLNEED`, and flushes/invalidates page cache for `DONTNEED`.

## Important APIs/Data Structures

- `generic_fadvise()` is the core implementation for advice values against a `struct file`, offset, and length.
- `vfs_fadvise()` dispatches to `file->f_op->fadvise` when provided, otherwise to `generic_fadvise()`.
- `ksys_fadvise64_64()` resolves an fd to a file and calls the VFS helper.
- `SYSCALL_DEFINE4(fadvise64_64)`, optional `fadvise64`, and optional compat syscall wrappers expose the implementation to userspace.
- `file->f_ra.ra_pages` and `file->f_mode` store the persistent per-file effects for normal, random, sequential, and noreuse hints.

## Control Flow

The generic path rejects FIFOs, missing mappings, negative offsets, and negative lengths. For DAX inodes or the noop backing device it validates advice values but otherwise ignores them. It computes an inclusive `endbyte`, treating `len == 0` or unsigned overflow as through `LLONG_MAX`.

`POSIX_FADV_NORMAL` restores backing-device default readahead and clears random/noreuse mode bits. `RANDOM` sets `FMODE_RANDOM`. `SEQUENTIAL` doubles readahead and clears random mode. `WILLNEED` translates the byte range to page indexes and calls `force_page_cache_readahead()`. `NOREUSE` sets `FMODE_NOREUSE`. `DONTNEED` first starts writeback for the range, then invalidates only full pages in the requested region, preserving partial boundary pages; it drains local LRU state first and retries with a global drain if invalidation reports failures.

## Dependencies

The file depends on VFS file/inode structures, page-cache and readahead helpers, backing device information, writeback helpers from `filemap.c`, LRU drain/invalidation APIs, syscall wrappers, fd-class cleanup helpers, and DAX/noop-backing-device checks.

## Integration Points

Filesystems can override advice behavior through `file_operations::fadvise`. Otherwise this generic implementation integrates directly with file readahead state and mapping invalidation. The exported `generic_fadvise()` and `vfs_fadvise()` functions are available to in-kernel callers, while syscall wrappers expose the same logic to userspace when advice syscalls are configured.

## Risks

Range arithmetic must avoid signed overflow; the implementation explicitly uses unsigned addition before computing the inclusive end. `DONTNEED` deliberately preserves partial pages, which may surprise callers expecting exact-byte eviction but avoids discarding unrelated cached data. Invalidating pages that are still on remote CPU LRU caches may fail on the first pass, requiring `lru_add_drain_all()`. DAX and noop backing devices accept valid advice but do nothing.

## Test/Build Signals

Build exposure depends on `CONFIG_ADVISE_SYSCALLS`, architecture syscall wants, and compat syscall configuration. Runtime behavior is observable through changed readahead behavior, cache invalidation effects, and returned errno values: `-ESPIPE`, `-EINVAL`, `-EBADF`, or zero for accepted advice.
