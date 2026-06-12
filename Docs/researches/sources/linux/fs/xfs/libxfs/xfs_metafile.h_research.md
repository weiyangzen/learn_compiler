# Research: sources/linux/fs/xfs/libxfs/xfs_metafile.h

## Purpose
Declares metadata file flag constants, metadata inode flag manipulation functions, reservation accounting APIs, and external metadata inode lookup hooks.

## Important APIs and Data Structures
Defines `XFS_METAFILE_DIFLAGS` and `XFS_METADIR_DIFLAGS` as required inode flag sets. Declares `xfs_metafile_type_str`, `xfs_metafile_set_iflag`, `xfs_metafile_clear_iflag`, `xfs_metafile_resv_critical`, `xfs_metafile_resv_alloc_space`, `xfs_metafile_resv_free_space`, `xfs_metafile_resv_free`, `xfs_metafile_resv_init`, `xfs_trans_metafile_iget`, and `xfs_metafile_iget`.

## Control Flow
There is no standalone control flow. The constants define mandatory inode state for files and directories; callers use the reservation APIs around metadata file block allocation and teardown.

## Dependencies
Depends on XFS inode flags, mount, transaction, allocation arg, inode, and `enum xfs_metafile_type` definitions. The two iget functions are intentionally supplied externally by kernel or userspace code.

## Integration Points
Included by metadir, inode verifier, and metadata btree allocation code. The required flags are checked by dinode verification and set during metadata inode creation. The iget hooks connect shared libxfs code to environment-specific inode lookup.

## Risks
Changing required flag masks changes the verifier contract for all metadata inodes. External hook declarations must stay aligned with kernel and userspace implementations.

## Test and Build Signals
Build signals include successful linkage of external iget hooks and users of the reservation APIs. Runtime coverage includes metadata inode creation, verifier checks for required flags, and metadata reservation accounting.
