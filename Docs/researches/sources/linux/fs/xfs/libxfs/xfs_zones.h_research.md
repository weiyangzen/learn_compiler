# Research: sources/linux/fs/xfs/libxfs/xfs_zones.h

## Purpose
This header defines constants and the public validation API for zoned XFS realtime devices. The constants encode reserved-zone policy for garbage collection and open-zone limits.

## Important APIs/Data Structures
- `XFS_GC_ZONES`, `XFS_RESERVED_ZONES`, and `XFS_MIN_ZONES` express minimum zone reservations for GC and user writes.
- `XFS_OPEN_GC_ZONES` and `XFS_MIN_OPEN_ZONES` reserve open-zone capacity for GC progress.
- `XFS_DEFAULT_MAX_OPEN_ZONES` supplies a default limit when the device does not report one.
- `xfs_validate_blk_zone` validates a `struct blk_zone` against XFS expected geometry and returns a write pointer.

## Control Flow
The header contains declarations and constants only. Runtime validation is implemented in `xfs_zones.c`; allocator and GC policy consumes the constants.

## Dependencies
It forward-declares `struct xfs_rtgroup` and `struct blk_zone`, and the validation prototype depends on `struct xfs_mount` and `xfs_rgblock_t` being visible to callers.

## Integration Points
Included by zoned realtime setup and validation code. The reservation constants integrate with the zoned allocator and garbage collector assumptions for forward progress.

## Risks
Changing reservation constants can affect ENOSPC behavior and GC liveness. The default open-zone limit is a policy choice; setting it too high or low can hurt device compatibility or throughput.

## Test/Build Signals
Compile coverage catches prototype drift. Runtime signals include zoned allocation/GC tests, mount validation on devices with and without open-zone limits, and low-free-space forward-progress tests.
