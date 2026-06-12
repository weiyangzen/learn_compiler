# Research: sources/linux/fs/remap_range.c

## Purpose
`remap_range.c` implements generic VFS checks and helpers for file cloning and deduplication. It validates ranges, compares source and destination bytes for dedupe, and dispatches clone/dedupe requests to filesystem `remap_file_range` methods.

## Important APIs/data structures
Exported APIs are `remap_verify_area`, `generic_remap_file_range_prep`, `vfs_clone_file_range`, `vfs_dedupe_file_range_one`, and `vfs_dedupe_file_range`. The internal `__generic_remap_file_range_prep` also supports DAX compare operations. User-facing dedupe data flows through `struct file_dedupe_range` and `struct file_dedupe_range_info`.

## Control flow
Clone checks require same superblock, generic read/write eligibility, source read permission, destination write permission, and filesystem `remap_file_range`. Generic prep rejects immutable, swapfile, directory, non-regular, unaligned, wrapping, overlapping, and limit-violating ranges; it waits for direct I/O, flushes page-cache ranges, compares bytes for dedupe, adjusts partial EOF blocks, and calls `file_modified` for clone. Dedupe verifies each destination fd, mount write access, caller permission, same superblock, destination type, and remap support before invoking `remap_file_range` with `REMAP_FILE_DEDUP`.

## Dependencies
The file depends on VFS file/inode helpers, security and fsnotify permissions, page-cache folios, DAX compare helpers, mount write accounting, generic write limits from `read_write.c`, splice/remap flags, and user ABI structures.

## Integration points
Filesystems implement `file_operations->remap_file_range` and can call `generic_remap_file_range_prep` before modifying extents. `vfs_clone_file_range` and `vfs_dedupe_file_range` are common higher-level entry points used by ioctl/syscall paths.

## Risks
Incorrect range validation can corrupt file data through overlapping clone, partial EOF block remap, or cross-superblock misuse. Dedupe correctness depends on stable byte comparison after flushing and inode locking by callers/filesystems. Permission logic for dedupe is broader than write-fd-only behavior and must stay aligned with ABI expectations. Large dedupe requests are capped to 1 GiB per call.

## Test/build signals
Runtime signals include clone and dedupe tests for same/different files, same/different superblocks, overlapping ranges, block alignment, partial EOF blocks, DAX and non-DAX comparison, immutable/swapfile rejection, permission cases, and `FILE_DEDUPE_RANGE_DIFFERS` reporting.
