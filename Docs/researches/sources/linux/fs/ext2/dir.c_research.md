# Research: sources/linux/fs/ext2/dir.c

## Purpose
This file owns ext2 directory-entry layout handling on top of the page/folio cache. It validates directory blocks, scans and emits entries, finds names, adds/deletes/updates directory entries, creates `.` and `..`, checks directory emptiness, and exposes directory file operations.

## Important APIs/Data Structures
- `ext2_dir_entry_2` is used through the local alias `ext2_dirent`; entries store inode, record length, name length, optional file type, and name bytes.
- `ext2_find_entry()`, `ext2_inode_by_name()`, and `ext2_dotdot()` locate directory entries and return mapped folios that callers must release.
- `ext2_add_link()`, `ext2_delete_entry()`, `ext2_set_link()`, `ext2_make_empty()`, and `ext2_empty_dir()` are the mutation/query primitives used by `namei.c`.
- `ext2_dir_operations` supplies directory open/release/llseek/read/iterate/ioctl/fsync/lease operations.
- `file->private_data` stores a directory i_version cookie used to revalidate seek positions after directory mutation.

## Control Flow
Directory reads use `ext2_readdir()`: it validates position, checks whether directory i_version changed, maps each folio with `ext2_get_folio()`, validates unchecked folios through `ext2_check_folio()`, optionally revalidates the offset to an entry boundary, and emits nonzero-inode entries through `dir_emit()`.

Name lookup scans from the cached `i_dir_start_lookup` page, wraps around, and returns `-ENOENT` if no matching entry is found. Mutation helpers lock the target folio, prepare block-backed storage with `ext2_get_block`, edit the directory entry bytes, commit the chunk, update times/i_version, clear the stale btree/index flag, dirty the directory inode, and honor dirsync via filemap and metadata sync.

Adding a link searches existing free space or extends the directory at `i_size`. Deleting merges the removed entry into the previous record where possible. Making an empty directory writes the first chunk with `.` and `..`. Emptiness scans all entries and accepts only the correct dot entries.

## Dependencies
The file depends on `ext2.h`, buffer-head block mapping, folio/pagecache APIs, file locks, swap/pagemap helpers, and inode versioning. It calls `ext2_get_block()` for directory block allocation and `ext2_ioctl()`/`ext2_compat_ioctl()` through directory file operations.

## Integration Points
- `namei.c` uses the exported directory primitives to implement VFS create, lookup, link, unlink, mkdir, rmdir, and rename.
- `inode.c` installs `ext2_dir_operations` and `ext2_aops` for directory inodes.
- `exportfs` style parent lookup in ext2 uses `ext2_dotdot()` indirectly via `ext2_get_parent()` in `namei.c`.
- Directory file type support integrates with the `EXT2_FEATURE_INCOMPAT_FILETYPE` superblock feature.

## Risks
- Directory-entry validation must catch short, unaligned, overlong, cross-block, out-of-range-inode, and page-boundary-spanning records.
- Folio kmap/release nesting is explicitly constrained; callers that keep returned entries must release with the matching folio.
- Directory mutation must update record lengths carefully to avoid creating zero-length entries or entries spanning chunk boundaries.
- Readdir offset cookies can become stale after mutations; i_version revalidation reduces but does not remove the need for conservative offset validation.
- Dirsync paths can expose I/O errors from data or metadata writeback.

## Test/Build Signals
- Directory tests should cover lookup wraparound, adding into free slots, directory extension, duplicate-name rejection, deletion/merge behavior, readdir after mutation, and `.`/`..` creation.
- Corruption tests should exercise invalid `rec_len`, invalid `name_len`, invalid inode numbers, non-chunk-aligned sizes, and zero-length entries.
- Rename/rmdir tests should verify `ext2_empty_dir()` and `ext2_set_link()` behavior through `namei.c`.
- Synchronous and dirsync mount tests should observe write-and-wait behavior from `ext2_handle_dirsync()`.
