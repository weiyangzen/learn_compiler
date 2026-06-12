# Research: sources/linux/fs/freevxfs/vxfs_dir.h

## Purpose
This header defines the on-disk VxFS directory block and directory entry formats plus macros for directory record sizing and block overhead.

## Important APIs/Data Structures
Important definitions are `struct vxfs_dirblk`, `struct vxfs_direct`, `VXFS_NAMELEN`, `VXFS_DIRPAD`, `VXFS_NAMEMIN`, `VXFS_DIRROUND()`, `VXFS_DIRLEN()`, and `VXFS_DIRBLKOV()`.

## Control Flow
There is no standalone control flow. Directory lookup and readdir code use these structures to skip block headers, walk variable-length records, and compare or emit names.

## Dependencies
The header depends on `__fs16` and `__fs32` types and `fs16_to_cpu()` from the VxFS superblock header context.

## Integration Points
`vxfs_lookup.c` is the primary consumer for scanning directory contents. `vxfs_super.c` uses `VXFS_NAMELEN` for statfs `f_namelen`.

## Risks
Malformed `d_reclen`, `d_nhash`, or name lengths can make directory scanning skip incorrectly or stop early. The macros assume 4-byte alignment and correct endian conversion by callers.

## Test/Build Signals
Build signals are inclusion by lookup and superblock code. Runtime signals include successful lookup of names up to `VXFS_NAMELEN`, correct dot-dot emission from inode metadata, and directory iteration that respects record lengths and block overhead.
