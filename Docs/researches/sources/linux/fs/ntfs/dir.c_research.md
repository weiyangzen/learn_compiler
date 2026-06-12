# Research: sources/linux/fs/ntfs/dir.c

## Purpose

`dir.c` implements NTFS directory operations around the `$I30` filename index. It provides name lookup, directory iteration, empty-directory checks, directory open/release bookkeeping, and directory fsync. The file bridges Linux VFS directory callbacks to NTFS index-root/index-allocation records, Unicode filename collation, dcache alias handling for DOS short names, and metadata sync of parent directory index state.

## Important APIs/data structures

- `__le16 I30[5]` is the global little-endian `$I30` index name used by directory and index code.
- `ntfs_lookup_inode_by_name()` searches a directory index for a Unicode name and returns an NTFS MFT reference or `ERR_MREF(errno)`. It may allocate `struct ntfs_name` for case-insensitive or DOS-name alias handling.
- `ntfs_check_empty_dir()` verifies a directory's resident `$INDEX_ROOT` has only the end entry.
- `ntfs_dir_ops` wires VFS `.iterate_shared`, `.fsync`, `.open`, `.release`, ioctl, and lease handlers.
- `struct ntfs_file_private` stores a resume key, key length, end-of-iteration flag, and current synthetic directory position across `readdir` calls.
- `struct ntfs_index_ra` tracks MFT page ranges for readahead during directory iteration.

## Control flow

`ntfs_lookup_inode_by_name()` maps the directory MFT record, finds resident `$INDEX_ROOT:$I30`, and scans root entries with strict bounds checks. It first tests exact case-sensitive equality, tracks a single permissible case-insensitive match when the mount permits it or the candidate is a DOS name, and uses `ntfs_collate_names()` to decide whether to continue or descend. If a child node is present, it opens the `$INDEX_ALLOCATION:$I30` fake inode with `ntfs_index_iget()`, reads the relevant folio, copies one page into a temporary buffer, applies MST fixups, validates the `INDX` block, and repeats the scan. It returns an exact match immediately, returns the cached insensitive match at a leaf, or returns `-ENOENT`; corruption paths log and convert to I/O-style failures.

`ntfs_readdir()` emits `"."` and `".."`, allocates a conversion buffer and index context, then either resumes from a stored key through `ntfs_index_lookup()` or starts from `$INDEX_ROOT`. It uses `ntfs_index_walk_down()` and `ntfs_index_next()` to enumerate in collation order. For each entry it checks consistency, advances a synthetic position by index-entry length, records MFT-page readahead ranges, and calls `ntfs_filldir()`. If `dir_emit()` fills the caller buffer, it stores the current index key in `file->private_data` for the next iteration.

`ntfs_filldir()` filters DOS namespace entries, root self references, hidden files, and system files according to mount options. It converts UTF-16 names to the mounted NLS charset, determines `DT_DIR`, `DT_REG`, or a reparse-derived type, then emits the dirent. The historical page-lock drop/relock path is retained in the helper signature, though current calls pass `NULL` for the page.

`ntfs_dir_fsync()` flushes related parent directory index allocation inodes for each `$FILE_NAME` hard link, waits dirty directory pages, writes the directory MFT record, its `$BITMAP:$I30` attribute inode if cached, global MFT/bitmap inodes, and finally syncs the block device.

## Dependencies

This file depends on NTFS attribute search (`ntfs_attr_get_search_ctx`, `ntfs_attr_lookup`), MFT mapping (`map_mft_record`, `unmap_mft_record`), filename collation/conversion helpers (`ntfs_are_names_equal`, `ntfs_collate_names`, `ntfs_ucstonls`), index helpers from `index.c`, fake index inode opening from `inode.c`, reparse tag type resolution, Linux VFS directory APIs, folio/page-cache APIs, rbtrees, and block-device sync.

## Integration points

The lookup function is consumed by namei-layer directory lookup and returns alias information via `struct ntfs_name` declared in `dir.h`. Directory iteration relies on the generic index context traversal implemented in `index.c` but performs its own `$INDEX_ROOT` setup for the initial pass. Directory fsync coordinates with inode writeback, index allocation fake inodes, bitmap attribute fake inodes, and volume-level metadata inodes. `ntfs_dir_ops` is selected from `inode.c` through `ntfs_set_vfs_operations()` for non-attribute directory inodes.

## Risks

Directory parsing is corruption-sensitive: index-entry length, key length, index block size, VCN values, page boundary assumptions, and duplicate case-insensitive matches all cause abort paths. Lookup copies only one page for index allocation reads, so it relies on the inode loader rejecting index block sizes larger than `PAGE_SIZE`. Resume-key readdir state must remain compatible with concurrent directory mutation; stale keys cause `ntfs_index_lookup()` failure and iteration termination. Several error paths intentionally return zero from `ntfs_readdir()` after recording state, which may hide low-level inconsistencies from userspace while preserving VFS iteration behavior. Fsync has broad metadata reach and can skip parent/index failures by continuing, which favors best-effort sync over hard failure reporting.

## Test/build signals

Relevant build signals are successful compilation of NTFS with directory, index, reparse, and ioctl symbols resolved. Runtime signals include lookup of exact, case-insensitive, and DOS short names; `readdir` across small resident and large allocation-backed directories; hidden/system-file filtering; `telldir`/resume behavior after partial buffers; empty directory removal checks; fsync on hard-linked files/directories; and fault injection for corrupt index entries, bad VCNs, missing `$INDEX_ROOT`, and I/O failures in index allocation reads.
