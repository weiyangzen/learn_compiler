# Research: sources/linux/fs/btrfs/fiemap.h

## Purpose

`fiemap.h` is the narrow public header for Btrfs FIEMAP support. It exposes the Btrfs implementation entry point that maps a file's logical ranges to FIEMAP records for userspace.

## Important APIs and Data Structures

- Includes `<linux/fiemap.h>` for `struct fiemap_extent_info` and FIEMAP flag definitions.
- Declares `int btrfs_fiemap(struct inode *inode, struct fiemap_extent_info *fieinfo, u64 start, u64 len);`.
- The header does not define Btrfs-private FIEMAP structures; those remain local to `fiemap.c`.

## Control Flow

Callers include this header to invoke `btrfs_fiemap()`. The implementation prepares and validates the generic FIEMAP request, optionally waits for ordered extents for synchronous FIEMAP, locks the Btrfs inode, scans file extent items and delalloc state, and fills `fieinfo` through the generic FIEMAP helper.

## Dependencies

The header depends only on Linux FIEMAP definitions. It references `struct inode` and fixed-width Btrfs/Linux integer types used throughout the filesystem headers; concrete implementation dependencies are isolated in `fiemap.c`.

## Integration Points

- Btrfs inode/file operation setup uses this declaration for the FIEMAP callback.
- `fiemap.c` is the matching implementation and is responsible for Btrfs-specific extent item, delalloc, compression, prealloc, and shared-extent handling.
- Generic VFS FIEMAP code supplies `struct fiemap_extent_info` and consumes the records filled by Btrfs.

## Risks

- The API is small, so most risk is contract drift: changing the signature must be coordinated with inode operation users and `fiemap.c`.
- Because the header does not expose locking requirements, callers must rely on `btrfs_fiemap()` to do its own preparation and inode locking.
- The header includes only generic FIEMAP definitions; if standalone compilation paths require explicit declarations for `struct inode` or `u64`, they must already come from surrounding kernel includes.

## Test and Build Signals

- Build signal is straightforward: any Btrfs file/inode operation that references `btrfs_fiemap()` must compile and link with `fiemap.c`.
- Runtime signals come from FIEMAP ioctl tests over Btrfs files with normal extents, holes, inline data, preallocation, compression, delalloc, and shared extents.
