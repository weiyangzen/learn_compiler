# Research: sources/linux/fs/ext4/fsmap.h

## Purpose
`fsmap.h` defines ext4's internal representation for the `FS_IOC_GETFSMAP` query path. It bridges the generic userspace `struct fsmap` interface and ext4's block-oriented internal reporting implemented in `fsmap.c`.

## Important APIs and Data Structures
`struct ext4_fsmap` describes one mapping in filesystem-block units: list node, device id, flags, physical start, owner, and length. `struct ext4_fsmap_head` wraps query flags, output flags, result limits, result count, and two keys for low and high bounds.

The exported helpers are `ext4_fsmap_from_internal()`, `ext4_fsmap_to_internal()`, and `ext4_getfsmap()`. `ext4_fsmap_format_t` is the callback used by `ext4_getfsmap()` to format each internal mapping into the caller's buffer.

The header defines query callback return codes `EXT4_QUERY_RANGE_ABORT` and `EXT4_QUERY_RANGE_CONTINUE`, plus special owner ids for free space, unknown space, static filesystem metadata, external log, inode tables, group descriptors, reserved descriptors, block bitmaps, and inode bitmaps.

## Control Flow
The header does not execute logic directly. Its contract supports a query flow where generic ioctl code converts userspace keys into `ext4_fsmap`, calls `ext4_getfsmap()`, and receives formatted records through the supplied formatter callback.

## Dependencies
It depends on generic fsmap constants such as `FMR_OWN_FREE`, `FMR_OWN_UNKNOWN`, `FMR_OWNER`, and `FMH` flags supplied by Linux fsmap headers. It also depends on kernel list infrastructure through `struct list_head` embedded in `struct ext4_fsmap`.

## Integration Points
`fsmap.c` implements the declared conversion and query functions. The ext4 ioctl layer is the natural consumer of `ext4_getfsmap()`, while the mballoc layer supplies free-space range enumeration used to build records.

The owner constants form a public reporting vocabulary: changing them would affect tools interpreting `FS_IOC_GETFSMAP` output.

## Risks
The internal units are blocks, while generic `struct fsmap` uses byte offsets. Incorrect conversion shifts in either direction would produce misleading physical ranges. The device id field must also align with encoded block-device ids from the main filesystem device or external journal device.

Because `struct ext4_fsmap` embeds a list node, callers must not pass stack or userspace structs into list-management code unless they are intentionally internal records.

## Test and Build Signals
Compilation of `fsmap.c` validates the declarations. Runtime confidence comes from `FS_IOC_GETFSMAP` queries that include free regions, fixed metadata, data-device records, and external-journal records when present. Boundary tests should verify low and high keys, count-only queries, and repeated calls using the previous returned record as the next low key.
