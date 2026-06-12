# Research: sources/linux/fs/xfs/libxfs/xfs_ondisk.h

## Purpose
Provides compile-time assertions that XFS on-disk, log, and ioctl/UABI structures have the expected sizes, offsets, and constant values across compiler and architecture combinations.

## Important APIs and Data Structures
Defines assertion macros `XFS_CHECK_STRUCT_SIZE`, `XFS_CHECK_OFFSET`, `XFS_CHECK_VALUE`, and `XFS_CHECK_SB_OFFSET`. The single function `xfs_check_ondisk_structs` checks dinodes, dquots, btrees, directory/attribute structures, realtime structures, log formats, parent pointer ioctls, superblock offsets, timestamp ranges, quota expiration ranges, and selected ioctl structs.

## Control Flow
There is no runtime algorithm beyond the init-time inline function containing static assertions. Compilation fails if any checked size, offset, or constant differs from the expected on-disk or UABI contract.

## Dependencies
Depends on all structure definitions being visible before inclusion, including XFS format, log format, directory/attr, realtime, parent pointer, quota, and ioctl structures. Uses `static_assert`, `sizeof`, and `offsetof`.

## Integration Points
Called during XFS initialization to force build-time validation of persistent formats. It cross-checks definitions from `xfs_log_format.h`, inode/dquot formats, superblock structures, and user ABI headers.

## Risks
These checks protect persistent disk and journal compatibility. A failing assertion can indicate a real ABI break, but missing checks for a changed structure could allow accidental format drift. Some architecture-dependent structures are deliberately omitted, so developers must know which contracts are not covered.

## Test and Build Signals
The primary signal is compilation: any mismatch triggers a static assertion failure with the expected size or offset. Cross-architecture builds are especially important because padding and alignment differences are a major target of these checks.
