# Research: sources/linux/fs/xfs/xfs_file.h

## Purpose
This header exposes the XFS regular-file and directory VFS operation tables plus the fallocate alignment helper.

## Important APIs and Data Structures
- `xfs_file_operations` is the regular-file `struct file_operations` table.
- `xfs_dir_file_operations` is the directory `struct file_operations` table.
- `xfs_is_falloc_aligned` tests whether a file range aligns to the inode's fundamental allocation unit.

## Control Flow
The header contains no executable flow. It allows other XFS code to register or call the file operation tables and to use the same alignment rule as `xfs_file.c` for fallocate-like range operations.

## Dependencies
The declarations rely on VFS `struct file_operations`, XFS inode declarations, `loff_t`, and integer types from surrounding kernel headers.

## Integration Points
Mount/inode setup code uses the operation tables to expose XFS behavior to VFS. Range manipulation code can call `xfs_is_falloc_aligned` to match fallocate alignment semantics, including non-power-of-two realtime allocation units.

## Risks
The helper must stay semantically aligned with fallocate and exchange-range code. Divergence would allow one operation to accept a range that another operation rejects, especially for realtime inodes with non-power-of-two allocation units.

## Test and Build Signals
Build tests should confirm the extern operation tables match definitions in `xfs_file.c`. Functional tests should verify alignment behavior for regular blocksize allocation and realtime allocation units.
