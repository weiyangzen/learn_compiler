# Research: sources/linux/fs/xfs/xfs_fsmap.h

## Purpose
This header defines XFS internal fsmap request and record formats and declares the `GETFSMAP` ioctl entry point.

## Important APIs and Data Structures
- `struct xfs_fsmap` is the internal fsmap record with device, flags, physical address, owner, owner offset, and length in filesystem block-oriented units.
- `struct xfs_fsmap_head` carries input/output flags, record counts, and low/high keys.
- `struct xfs_fsmap_irec` is the internal record shape produced by rmap/free-space helpers before final formatting.
- `xfs_ioc_getfsmap` handles the userspace ioctl.

## Control Flow
The header contains no executable flow. Its structures support the implementation flow of converting userspace `struct fsmap_head` into internal keys, querying devices, and converting internal records back to userspace `struct fsmap`.

## Dependencies
The header depends on XFS file offset/block count types, device ids, Linux fsmap types, and VFS user pointer annotations.

## Integration Points
`xfs_fsmap.c` consumes all structures and the ioctl prototype. Ioctl dispatch includes this header to call `xfs_ioc_getfsmap`. Rmap and allocation code indirectly populate `struct xfs_fsmap_irec` through callbacks.

## Risks
Unit conversion is central: internal fields are not all byte units, while userspace fsmap records are byte-addressed. Any caller constructing keys must use the conversion helpers in the implementation rather than assuming field units.

## Test and Build Signals
Build tests should verify structure declarations match implementation usage. ABI tests should exercise key conversion and output record formatting through `xfs_ioc_getfsmap`, not by directly constructing internal records.
