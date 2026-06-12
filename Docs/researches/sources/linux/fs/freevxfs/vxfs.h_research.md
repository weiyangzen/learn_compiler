# Research: sources/linux/fs/freevxfs/vxfs.h

## Purpose
This header defines the FreeVxFS superblock format, in-memory superblock private state, byte-order helpers, VxFS mode constants, inode organization constants, and filesystem-private access macros.

## Important APIs/Data Structures
Important definitions include `VXFS_SUPER_MAGIC`, `VXFS_ROOT_INO`, `struct vxfs_sb`, `struct vxfs_sb_info`, `enum vxfs_byte_order`, `fs16_to_cpu()`, `fs32_to_cpu()`, `fs64_to_cpu()`, `enum vxfs_mode`, type-test macros such as `VXFS_ISDIR()` and `VXFS_ISFSH()`, organization macros such as `VXFS_ISEXT4()` and `VXFS_ISIMMED()`, and `VXFS_SBI()`.

## Control Flow
There is no executable control flow beyond inline endian conversion. Runtime users set `vsi_raw`, `vsi_bp`, metadata inode pointers, OLT locations, and byte order during mount; later code uses the conversion helpers and type macros to interpret on-disk fields.

## Dependencies
The header depends on Linux integer types and endian helpers through included kernel headers. It is included by most FreeVxFS implementation files.

## Integration Points
`vxfs_super.c` populates `struct vxfs_sb_info`, `vxfs_inode.c` interprets mode and organization fields, `vxfs_olt.c` fills OLT-derived locations, and lookup/statfs code reads superblock constants.

## Risks
Incorrect byte-order selection would corrupt interpretation of all on-disk values. The mode namespace includes VxFS internal file types above standard Unix file type bits, so callers must use the provided masks and avoid exposing internal types as normal VFS modes.

## Test/Build Signals
Build signals are broad because most FreeVxFS files include this header. Runtime signals include successful superblock magic/version parsing, correct statfs fields, and correct inode type recognition for root, fileset header, and inode-list inodes.
