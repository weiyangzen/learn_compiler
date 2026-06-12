# Research: sources/linux/fs/ufs/file.c

## Purpose
`file.c` defines regular-file operations for UFS by delegating most behavior to generic Linux file and splice helpers.

## Important APIs/Data Structures
- `ufs_file_operations` provides `.llseek`, `.read_iter`, `.write_iter`, `.mmap_prepare`, `.open`, `.fsync`, `.splice_read`, `.splice_write`, and `.setlease`.

## Control Flow
There is no custom control flow beyond VFS dispatch through the file-operations table. Reads, writes, mmap setup, fsync, splice, and leases are handled by generic helpers.

## Dependencies
This file depends on Linux VFS file APIs, file locking/lease support, and UFS headers for symbol consistency.

## Integration Points
`inode.c` assigns `ufs_file_operations` to regular file inodes in `ufs_set_inode_ops()`. Actual block mapping and writeback behavior comes from `ufs_aops` in `inode.c`.

## Risks
Because file operations are generic, UFS-specific correctness depends on address-space operations and inode setattr/truncation rather than this table. Write support risk is controlled elsewhere by mount/config behavior.

## Test/Build Signals
Build signals are successful linkage of generic file helpers. Runtime signals should focus on regular file read/write/mmap/splice/fsync flows, with block allocation and truncation verified through `inode.c` and `balloc.c`.

