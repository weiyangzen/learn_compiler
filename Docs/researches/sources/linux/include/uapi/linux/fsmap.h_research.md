# Research: sources/linux/include/uapi/linux/fsmap.h

## Purpose
This header defines the `FS_IOC_GETFSMAP` reverse-mapping ABI for querying filesystem ownership of physical storage ranges.

## Important APIs/Data Structures
`struct fsmap` describes one mapping with device, flags, physical offset, owner, file offset, length, and reserved fields. `struct fsmap_head` carries input/output flags, record capacity/count, low/high keys, and a flexible record array. Helpers `fsmap_sizeof` and `fsmap_advance` support buffer sizing and paginated iteration. Flags include `FMH_OF_DEV_T`, `FMR_OF_PREALLOC`, `FMR_OF_ATTR_FORK`, `FMR_OF_EXTENT_MAP`, `FMR_OF_SHARED`, `FMR_OF_SPECIAL_OWNER`, and `FMR_OF_LAST`.

## Control Flow
Userspace creates a header with low/high keys and a record capacity, issues `FS_IOC_GETFSMAP`, processes returned mappings, and advances the low key to continue iteration.

## Dependencies
It includes `linux/types.h`. The ioctl uses `_IOWR('X', 59, struct fsmap_head)`.

## Integration Points
It integrates with filesystems that expose reverse maps, space accounting tools, scrub/repair tools, and physical layout diagnostics.

## Risks
The record array is variable length and requires correct allocation. Special owner encoding is filesystem-defined, so generic tools must handle unknown owner types. Reserved fields must be zero for forward compatibility.

## Test/Build Signals
Signals include xfstests for GETFSMAP, filesystem reverse-map tests, userspace iteration tests, and header compile checks.
