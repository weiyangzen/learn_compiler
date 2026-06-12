# Research: sources/linux/fs/gfs2/dir.h

## Purpose
Declares the GFS2 directory API, directory addition scratch state, directory hash helpers, and dirent initialization helpers.

## Important APIs and Data Structures
- `struct gfs2_diradd` records required blocks, a found dirent, buffer head, and whether to save the location between allocation check and add.
- Directory APIs include search, check, add, delete, read, rename-inode update, exhash deallocation, allocation-required query, new-buffer creation, and hash invalidation.
- `gfs2_disk_hash()` computes the CRC32-based on-disk hash.
- `gfs2_str2qstr()` and `gfs2_qstr2dirent()` initialize qstrs and on-disk dirents.
- `gfs2_qdot` and `gfs2_qdotdot` are declared for dot and dotdot lookups.

## Control Flow
The header has no standalone runtime flow, but its inline helpers compute hashes and initialize dirent fields, including record length, name length, type, padding, and name bytes.

## Dependencies
Depends on Linux dcache and CRC32 helpers plus GFS2 on-disk directory entry structures made visible through included users of this header.

## Integration Points
Used by GFS2 lookup, inode, dentry, export, bmap, and directory implementation code. The hash helper must match both VFS dentry hashing in `dentry.c` and on-disk exhash directory lookup in `dir.c`.

## Risks
Dirent initialization leaves inode number and type zero until callers fill them; forgetting to fill them would create sentinel-like entries. The hash algorithm is on-disk format relevant and cannot be changed without compatibility consequences.

## Test and Build Signals
Build signals include successful compilation of all directory API callers. Runtime signals include matching hashes between lookup and directory storage and successful reuse of `struct gfs2_diradd` between allocation check and insertion.
