# Research: sources/linux/include/linux/fiemap.h

## Purpose
This header declares the VFS helpers used to implement the FIEMAP extent-reporting ioctl.

## Important APIs/Data Structures
`struct fiemap_extent_info` tracks fiemap request flags, mapped extent count, maximum extents, and the userspace extent array pointer. APIs include `fiemap_prep()` and `fiemap_fill_next_extent()`.

## Control Flow
Filesystem fiemap implementations call `fiemap_prep()` to validate request flags and initialize accounting, then call `fiemap_fill_next_extent()` as extents are discovered.

## Dependencies
It includes `uapi/linux/fiemap.h` for userspace ABI structures and `linux/fs.h` for filesystem types.

## Integration Points
The VFS ioctl layer and filesystem-specific extent walkers integrate through this common fill/validation contract.

## Risks
Extent count and userspace pointer handling are ABI-sensitive. Incorrect last-extent flags or count accounting can mislead backup, defrag, or sparse-file tools.

## Test/Build Signals
Build signals are filesystems implementing FIEMAP. Runtime signals include `ioctl(FS_IOC_FIEMAP)` tests over sparse, delayed-allocation, shared, and unwritten extents.
