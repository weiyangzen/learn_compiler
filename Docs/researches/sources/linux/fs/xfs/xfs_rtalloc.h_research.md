# Research: sources/linux/fs/xfs/xfs_rtalloc.h

## Purpose
`xfs_rtalloc.h` declares the XFS realtime allocator, mount, unmount, growfs, and free-extent recount interfaces. It also supplies no-op or `-ENOSYS` fallbacks when realtime support is not compiled.

## Important APIs/Data Structures
- `xfs_rtmount_readsb` and `xfs_rtmount_freesb` manage the realtime superblock buffer.
- `xfs_rtmount_init`, `xfs_rtmount_inodes`, and `xfs_rtunmount_inodes` initialize and release realtime mount state and metadata inodes.
- `xfs_growfs_rt` grows the realtime volume, and `xfs_growfs_check_rtgeom` validates proposed realtime geometry.
- `xfs_rtalloc_reinit_frextents` recounts free realtime extents from bitmap metadata.
- `xfs_rtallocate_rtgs` allocates realtime extents across realtime groups.
- The `CONFIG_XFS_RT` block exposes real APIs; the disabled block returns success for no-RT filesystems and errors for real RT use without support.

## Control Flow
When realtime support is enabled, mount code initializes realtime geometry, reads metadata inodes, and can grow or allocate from the realtime volume. Without `CONFIG_XFS_RT`, a filesystem with no realtime blocks mounts normally, while a filesystem requiring realtime support is rejected with `-ENOSYS`.

## Dependencies
This header depends on XFS mount, transaction, growfs, realtime block, and allocation length types. Implementation dependencies are in `xfs_rtalloc.c`.

## Integration Points
Mount and unmount paths call the mount initialization and inode loading/release functions. Bmap allocation calls `xfs_rtallocate_rtgs` for realtime files. Growfs ioctl paths call `xfs_growfs_rt` and geometry validation. Reflink and quota code interact with realtime support indirectly through allocation and mount feature constraints.

## Risks
There is a macro bug-like risk in the disabled `xfs_rtmount_inodes` definition: it references `mp` while its parameter is named `m`. If compiled in that configuration and used, this would fail to build. Runtime callers must also distinguish filesystems with no realtime section from realtime filesystems that cannot be supported.

## Test/Build Signals
Signals include build coverage with `CONFIG_XFS_RT=y` and disabled, mounting filesystems with and without realtime volumes, growfs realtime validation, allocation from realtime files, and recounting `sb_frextents` from realtime metadata.
