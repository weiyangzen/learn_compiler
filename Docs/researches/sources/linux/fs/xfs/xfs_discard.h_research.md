# Research: sources/linux/fs/xfs/xfs_discard.h

## Purpose
Declares the XFS discard/FITRIM interface.

## Important APIs/Data Structures
Forward-declares `struct fstrim_range`, `struct xfs_mount`, and `struct xfs_busy_extents`. Declares `xfs_discard_extents` for issuing discard I/O on busy extent lists and `xfs_ioc_trim` for handling the user FITRIM ioctl range.

## Control Flow
The header contains no executable flow. It exposes the two discard entry points to ioctl and extent-busy users.

## Dependencies
Callers must provide XFS mount and busy extent structures, and FITRIM callers use the Linux `fstrim_range __user` ABI. The implementation depends on block discard and allocator internals.

## Integration Points
Included by XFS ioctl code, extent-busy code, and the discard implementation. It separates the public discard surface from the allocator and realtime details in `xfs_discard.c`.

## Risks
`xfs_discard_extents` assumes ownership of the busy extent list lifetime through completion handling; callers must not touch the list after handing it off. `xfs_ioc_trim` operates on user pointers and must be called in ioctl context.

## Test/Build Signals
Build failures would show missing prototypes or user-pointer annotations. Runtime signals are successful FITRIM and online discard completion clearing busy extents.
