# Research: sources/linux/fs/freevxfs/vxfs_inode.h

## Purpose
This header defines the VxFS on-disk inode layout, in-memory inode-private layout, extent organization formats, typed extent constants, and the `VXFS_INO()` conversion helper.

## Important APIs/Data Structures
Important definitions include `VXFS_ISIZE`, `VXFS_NDADDR`, `VXFS_NIADDR`, `VXFS_NIMMED`, `VXFS_NTYPED`, typed extent masks and shifts, `VXFS_TYPED_PER_BLOCK()`, `struct vxfs_immed`, `struct vxfs_ext4`, `struct vxfs_typed`, `struct vxfs_typed_dev4`, `struct vxfs_dinode`, and `struct vxfs_inode_info`.

## Control Flow
There is no runtime control flow apart from the inline `VXFS_INO()` helper. Implementation files copy `struct vxfs_dinode` into `struct vxfs_inode_info`, then use the organization union to drive block mapping or inline data access.

## Dependencies
The header depends on fixed-width VxFS endian typedefs from `vxfs.h` and VFS `struct inode` definitions in includers.

## Integration Points
`vxfs_inode.c` consumes the disk and memory inode layouts, `vxfs_bmap.c` consumes extent unions, `vxfs_immed.c` consumes immediate data, and `vxfs_super.c` creates a slab cache for `struct vxfs_inode_info`.

## Risks
The organization union stores raw on-disk endian fields for later interpretation, so each user must convert fields at use sites. DEV4 typed extents are described but not supported by the mapper. Any mismatch with actual VxFS variant layouts would break metadata interpretation.

## Test/Build Signals
Build signals include widespread inclusion across the FreeVxFS driver. Runtime signals include correct mapping for ext4 and typed organizations, immediate data reads, and correct slab usercopy bounds for the immediate-data field.
