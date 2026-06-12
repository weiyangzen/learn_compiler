# Research: sources/linux/fs/adfs/dir.c

## Purpose
Implements ADFS directory-format-independent handling, including buffer I/O, iteration, object name fixups, lookup, and update dispatch.

## Important APIs/data structures
Key APIs are `adfs_dir_copyfrom`, `adfs_dir_copyto`, `adfs_dir_relse`, `adfs_dir_read_buffers`, `adfs_object_fixup`, `adfs_dir_update`, and exported directory/dentry operation tables. It uses `struct adfs_dir`, `struct object_info`, `adfs_dir_rwsem`, and format-specific `struct adfs_dir_ops` from the superblock.

## Control flow
Directory reads map object blocks through `__adfs_block_map`, read buffer_heads, and delegate format validation to `s_dir->read`. Iteration emits `.` and `..`, then calls the format-specific iterator. Name fixup translates RISC OS `/` to Linux `.` and optionally appends filetype suffixes. Updates take the write semaphore, read the parent directory, call format-specific update/commit, mark buffers dirty, optionally sync, or forget dirty buffers on failure.

## Dependencies
Depends on buffer_head I/O, VFS dir_context, ADFS map helpers, superblock format ops, hex helpers, and inode private parent/indaddr metadata.

## Integration points
Format-specific files such as `dir_f.c` provide the operations used here; inode and superblock code call lookup/update/iterate through this common layer.

## Risks
The global directory rwsem serializes all directory operations and may limit concurrency. Buffer indexing must handle multi-block directories safely. Failed write commits must forget buffers to avoid corrupting media. Name fixups can alter names that collide with Linux special entries.

## Test/build signals
Runtime signals include directory listing, lookup by case-insensitive name, rename/setattr directory entry updates, and safe failure on corrupt or hole-containing directories.
