# Research: sources/linux/fs/ext2/ioctl.c

## Purpose
This file implements ext2 ioctls and file-attribute get/set support. It exposes inode generation changes and per-file block reservation window sizing, and maps ext2 user-visible flags to the generic `fileattr` API.

## Important APIs/Data Structures
- `ext2_fileattr_get()` fills generic file attributes from ext2 inode flags.
- `ext2_fileattr_set()` validates and applies user-modifiable ext2 flags, then refreshes VFS inode flags.
- `ext2_ioctl()` handles `EXT2_IOC_GETVERSION`, `EXT2_IOC_SETVERSION`, `EXT2_IOC_GETRSVSZ`, and `EXT2_IOC_SETRSVSZ`.
- `ext2_compat_ioctl()` maps 32-bit generation ioctls to native commands under `CONFIG_COMPAT`.
- Reservation sizing uses `ext2_block_alloc_info` and `ext2_reserve_window_node`.

## Control Flow
Fileattr get is a direct mask-and-fill operation. Fileattr set rejects fsx-style attributes and quota files, updates only `EXT2_FL_USER_MODIFIABLE` bits, recomputes VFS inode flags with `ext2_set_inode_flags()`, updates ctime, and dirties the inode.

The ioctl dispatcher returns inode generation for GETVERSION. SETVERSION checks ownership/capability, obtains write access on the mount, copies the new generation from userspace, updates ctime and `i_generation` under the inode lock, marks dirty, and drops write access. GETRSVSZ returns the reservation goal size only for regular files with reservation enabled and allocation info initialized. SETRSVSZ checks mount/file type/ownership, copies the requested size, clamps to `EXT2_MAX_RESERVE_BLOCKS`, obtains write access, initializes allocation info under `truncate_mutex` if needed, and updates the reservation goal size.

## Dependencies
The file depends on `ext2.h`, capability checks, time/scheduler headers, compat support, mount write accounting, current task access, uaccess helpers, and generic fileattr APIs.

## Integration Points
- `file.c` and `dir.c` install `ext2_ioctl()` in file operation tables.
- `namei.c` and `file.c` install `ext2_fileattr_get()`/`ext2_fileattr_set()` in inode operation tables.
- `balloc.c` supplies `ext2_init_block_alloc_info()` and the reservation structures whose sizes are tuned here.
- `inode.c` supplies `ext2_set_inode_flags()` to propagate ext2 flags to VFS flags such as immutable, append-only, sync, noatime, dirsync, and DAX.

## Risks
- Userspace pointer access must return `-EFAULT` cleanly and preserve mount write accounting.
- Reservation ioctls depend on lazy allocation of `i_block_alloc_info`; allocation failure must return `-ENOMEM` without partially changing state.
- Fileattr changes must not allow users to modify quota files or unsupported fsx attributes.
- `i_generation` changes affect NFS/export file-handle stability and should remain permission-gated.

## Test/Build Signals
- Ioctl tests should cover generation get/set permissions, bad user pointers, mount write failures, and compat command translation.
- Reservation tests should cover disabled reservation mount, non-regular files, uninitialized allocation info, clamping above max, and ownership checks.
- Fileattr tests should cover immutable/append/noatime/sync/dirsync flag propagation and quota-file rejection.
