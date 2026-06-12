# Research: sources/linux/drivers/nvdimm/btt.h

## Purpose

This header defines the BTT on-media format constants and the in-memory structures shared by BTT implementation files. It documents arena metadata, map entry flag encoding, log group compatibility, free-list state, and the exported validation/version helpers.

## Important APIs/Data Structures

- Map entry macros split a 32-bit entry into an LBA and trim/error flags: `MAP_TRIM_MASK`, `MAP_ERR_MASK`, `MAP_LBA_MASK`, `ent_lba()`, `ent_e_flag()`, `ent_z_flag()`, and `ent_normal()`.
- `struct btt_sb` is the 4 KiB arena superblock with signature, BTT UUIDs, geometry, layout offsets, version fields, and checksum.
- `struct log_entry` and `struct log_group` define the two-entry-plus-padding flog lane format, including compatibility with the older `(0,2)` valid-slot layout.
- `struct free_entry` tracks the reserved block, flog subslot, next sequence, and pending media-error state for a lane.
- `struct arena_info` is the per-arena runtime view of the superblock, metadata offsets, free-list, RTT, map locks, and log indices.
- `struct btt` is the top-level translated block device runtime.

## Control Flow

- `btt.c` fills `struct arena_info` from either calculated layout values or parsed `struct btt_sb` values.
- Log processing reads `struct log_group`, detects valid `log_index[]` entries, then uses `struct free_entry` to rotate reserved blocks during writes.
- Map and log flags defined here are interpreted by BTT reads/writes to decide identity mappings, trims, media errors, and normal postmap entries.
- External helpers `nd_btt_arena_is_valid()` and `nd_btt_version()` are declared here for the BTT core to validate superblocks supplied by device setup code.

## Dependencies

- Includes only Linux types directly, but the structs embed forward references to NVDIMM, region, debugfs, disk, badblocks, mutex, spinlock, and list-head types that are included by the C files using this header.
- Depends on `ND_MAX_LANES` and `INT_LBASIZE_ALIGNMENT` from `nd.h` through users that include both headers.

## Integration Points

- `btt_devs.c` consumes `struct btt_sb` for version detection and superblock validation.
- `btt.c` is the main consumer of all structures and macros in this header.
- Namespace labels in `label.h` define BTT claim classes, while this header defines the actual BTT media layout once such a claim is attached.

## Risks

- Constants in this header describe persistent media ABI; changing field order, sizes, or flag meanings would corrupt compatibility with existing namespaces.
- `MAP_ENT_NORMAL` uses both trim and error flag bits set to encode normal state, so simple boolean reasoning about flags is misleading.
- The documented log padding compatibility is required for old namespaces; assuming only the current `(0,1)` layout would reject valid existing media.
- `BTT_DEFAULT_NFREE` ties lane/free-list count to `ND_MAX_LANES`, so lane-count assumptions affect on-media geometry.

## Test/Build Signals

- Compile-time `BUILD_BUG_ON()` checks in related code expect `struct btt_sb` to remain exactly 4 KiB.
- Compatibility tests should mount or scan BTT arenas with both supported log padding schemes.
- Metadata validation should cover checksum, UUID, version, offset, and flag combinations that use these definitions.
