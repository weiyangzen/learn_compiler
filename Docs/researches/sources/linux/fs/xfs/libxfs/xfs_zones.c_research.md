# Research: sources/linux/fs/xfs/libxfs/xfs_zones.c

## Purpose
This file validates block-layer zone descriptors for zoned XFS realtime devices. It checks zone size/capacity against RTG geometry, validates zone type and condition, and derives an XFS block write pointer for sequential zones.

## Important APIs/Data Structures
- `xfs_validate_blk_zone` is the public validator.
- `xfs_validate_blk_zone_seq` validates sequential-write-required zone conditions and computes `write_pointer`.
- `xfs_validate_blk_zone_conv` validates conventional zones.
- Inputs include `struct blk_zone`, expected zone size/capacity in filesystem blocks, zone number, and an output `xfs_rgblock_t` write pointer.

## Control Flow
The public function first checks capacity and length against expected geometry. It then dispatches by zone type. Sequential zones accept empty, open, closed, active, and full states, reject unsupported/offline/readonly/not-write-pointer states, and validate that active write pointers lie within zone start plus capacity. Conventional zones only accept `BLK_ZONE_COND_NOT_WP`.

## Dependencies
The implementation depends on block-layer zone constants, XFS mount block conversion macros, warning logging, and realtime group block types from `xfs_rtgroup.h`/`xfs_zones.h`.

## Integration Points
Zoned realtime mount or device-probing code can use this function to validate each hardware zone before treating it as an RTG. The constants declared in `xfs_zones.h` guide allocator/GC reservation policy for the same zoned feature.

## Risks
Uniform capacity is required, including the last zone; relaxing that would affect allocator and GC assumptions. Incorrect write pointer conversion can expose already-written space or hide free append space. Unsupported zone conditions are treated as mount-blocking validation failures.

## Test/Build Signals
Signals include zoned mount validation tests, synthetic `blk_zone` cases for each condition/type, warning messages for mismatched geometry, and write-pointer boundary tests.
