# Research: sources/linux/fs/ufs/dir.c

## Purpose
`dir.c` implements UFS directory entry lookup, validation, insertion, deletion, emptiness checks, dot-dot lookup, and directory iteration through Linux folios.

## Important APIs/Data Structures
- `ufs_find_entry()` searches for a named directory entry.
- `ufs_inode_by_name()` returns the inode number for a qstr.
- `ufs_set_link()` updates an existing directory entry to point to an inode.
- `ufs_add_link()` inserts a new entry, splitting or reusing record space.
- `ufs_delete_entry()` removes an entry by merging record lengths.
- `ufs_make_empty()` creates `.` and `..`.
- `ufs_empty_dir()` validates that only `.` and `..` remain.
- `ufs_dir_operations` exposes open/release/read/iterate/fsync/llseek/setlease.

## Control Flow
Directory folios are read with `ufs_get_folio()`, which validates record lengths, alignment, block-boundary constraints, name lengths, and inode number bounds once per folio. Lookup starts from the per-inode `i_dir_start_lookup` hint and wraps through all directory pages.

Insertion scans existing records and also handles expansion beyond `i_size`. It locks the folio, prepares the chunk through `ufs_prepare_chunk()`, splits a record when there is excess space, writes name/inode/type fields, commits the chunk, updates directory times, marks dirty, and performs directory sync if needed.

Iteration tracks an i_version cookie in `file->private_data`, revalidating offsets after directory changes. Deletion finds the previous record within the directory block, extends it over the deleted record, clears the inode, commits, timestamps, and syncs.

## Dependencies
This file depends on UFS directory layout helpers, endian conversions, folio/page-cache APIs, `ufs_prepare_chunk()` from `inode.c`, VFS directory iteration, and UFS superblock flags for 4.4BSD directory entry type fields.

## Integration Points
UFS namei code outside this work item calls these functions for namespace operations. `inode.c` installs `ufs_dir_operations` and `ufs_aops` on directory inodes. `ialloc.c` and namei use `ufs_make_empty()` and link insertion when creating directories.

## Risks
Directory record corruption can produce `-EIO` and logged filesystem errors. Record splitting/merging must respect `s_dirblksize` boundaries. Folio kmap release must use the right mapped address. Iteration cookies rely on inode i_version being incremented on mutation.

## Test/Build Signals
Behavioral tests should cover lookup wraparound, long names, duplicate insert rejection, directory expansion, deletion of first/non-first entries in a block, readdir during mutation, empty-directory detection, and 4.4BSD d_type emission. Build coverage requires folio APIs, VFS dir_context, and UFS helpers.

