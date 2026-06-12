# Research: sources/linux/fs/freevxfs/vxfs_olt.h

## Purpose
This header defines the on-disk VxFS Object Location Table header and record formats.

## Important APIs/Data Structures
Important definitions include `VXFS_OLT_MAGIC`, OLT record type constants, `struct vxfs_olt`, `struct vxfs_oltcommon`, `struct vxfs_oltfree`, `struct vxfs_oltilist`, `struct vxfs_oltcut`, `struct vxfs_oltsb`, `struct vxfs_oltdev`, and `struct vxfs_oltfshead`.

## Control Flow
There is no executable control flow. `vxfs_olt.c` uses the common record header to switch on record type and cast to specialized record layouts.

## Dependencies
The header depends on VxFS fixed-endian integer typedefs from `vxfs.h` and kernel integer types through includers.

## Integration Points
OLT records provide mount-time links from the superblock to fileset header and inode-list metadata. The record definitions document additional metadata types even when the current implementation ignores them.

## Risks
Several records include replica fields and device-specific records, but the implementation only uses primary entries. Cross-platform VxFS variants may populate structures differently, so unsupported record types or sizes can limit mount compatibility.

## Test/Build Signals
Build signals are inclusion by `vxfs_olt.c`. Runtime signals include correct recognition of `VXFS_OLT_FSHEAD` and `VXFS_OLT_ILIST` entries and rejection of invalid OLT magic.
