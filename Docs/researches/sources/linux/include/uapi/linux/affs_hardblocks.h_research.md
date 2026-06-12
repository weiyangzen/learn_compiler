# Research: sources/linux/include/uapi/linux/affs_hardblocks.h

## Purpose
`affs_hardblocks.h` exposes Amiga Rigid Disk Block and partition block structures for AFFS-related disk tooling.

## Important APIs/Data Structures
`struct RigidDiskBlock` contains disk geometry, block size, bad-block list, partition list, filesystem header list, controller metadata, and drive initialization fields. `struct PartitionBlock` contains partition geometry, environment values, flags, and names. Constants include `IDNAME_RIGIDDISK`, `IDNAME_PARTITION`, and `RDB_ALLOCATION_LIMIT`.

## Control Flow
Disk utilities scan media for the RDB signature, follow linked block lists, then parse partition blocks to discover Amiga partition layout and filesystem parameters.

## Dependencies
The header includes `linux/types.h` and otherwise describes standalone on-disk structures.

## Integration Points
It supports AFFS filesystem tooling, partition scanners, and compatibility code that must understand Amiga hardblock metadata.

## Risks
These structures encode on-disk big-endian historical formats; host interpretation must be careful. Linked block lists can be corrupt or cyclic, and fixed-size fields leave little room for validation metadata.

## Test/Build Signals
Signals include structure layout checks, parser tests against real or fixture RDB images, and corrupt-block tests for invalid signatures and partition chains.
