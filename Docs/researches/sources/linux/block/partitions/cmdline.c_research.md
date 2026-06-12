# Research: sources/linux/block/partitions/cmdline.c

## Purpose
This file implements the command-line partition parser driven by the `blkdevparts=` kernel parameter. It allows fixed-layout block devices to expose partitions without reading an on-disk partition table, which is common on embedded storage such as eMMC.

## Important APIs/Data Structures
- `struct cmdline_subpart` represents one configured partition with name, byte offset, byte size, and flags like read-only or power-up lock.
- `struct cmdline_parts` groups subpartitions under one target block-device name.
- Parsing helpers are `parse_subpart()`, `parse_parts()`, and `cmdline_parts_parse()`.
- `cmdline_parts_find()` matches a parsed definition to `state->disk->disk_name`.
- `cmdline_partition()` is the exported probe used by the generic partition core.

## Control Flow
- Boot-time `__setup("blkdevparts=", ...)` captures the raw command-line string into `cmdline`.
- On first probe, `cmdline_partition()` lazily parses that string into a linked list of `cmdline_parts`; parsing errors return `-1` and disable future retries.
- For a matching disk name, `cmdline_parts_set()` resolves implied offsets, clamps sizes to disk capacity, and writes partition entries via `add_part()`.
- `add_part()` stores metadata such as `volname` and propagates the read-only flag into `ADDPART_FLAG_READONLY`.
- `cmdline_parts_verifier()` performs an overlap scan and emits warnings for overlapping configured regions.

## Dependencies
- Uses `check.h` for generic partition state and metadata storage.
- Relies on kernel boot-parameter parsing, string parsing, `memparse()`, and generic allocation helpers.

## Integration Points
- Inserted near the front of `core.c` probe order so explicit command-line layouts override format autodetection for the named device.
- Produces normal partition metadata consumed later by `partitions/core.c` and userspace through sysfs and uevents.

## Risks
- Because configuration is string-driven, malformed command lines can suppress detection or create overlapping partitions.
- The parser mutates stored `from` and `size` fields when resolving implied extents, so repeated use assumes the parsed structures remain authoritative after normalization.
- The file defines a `PF_POWERUP_LOCK` flag but this parser only forwards the read-only bit to the partition core.

## Test/Build Signals
- High-value tests include valid multi-device `blkdevparts=` strings, omitted offsets, `-` sized tail partitions, overlap warnings, and disk-capacity truncation.
- Build success depends on boot-parameter registration and the partition core metadata fields used here.
