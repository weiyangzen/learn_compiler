# Research: sources/linux/block/partitions/of.c

## Purpose
Implements partition discovery from Open Firmware / device-tree `fixed-partitions` nodes instead of from on-disk metadata. It turns child `reg` properties into block partitions and propagates read-only and label metadata.

## Important APIs/Data Structures
- `of_partition(struct parsed_partitions *state)`: top-level scanner.
- `validate_of_partition()`: validates `reg` cell lengths and byte-to-sector alignment.
- `add_of_partition()`: converts one child node into a `parsed_partitions` entry and copies label metadata into `partition_meta_info`.
- Open Firmware helpers: `of_get_property()`, `of_n_addr_cells()`, `of_n_size_cells()`, `of_read_number()`, `of_property_read_bool()`.

## Control Flow
The scanner obtains the disk device’s OF node and only proceeds if it is compatible with `fixed-partitions`. It performs a first pass over child nodes to validate every `reg` property before publishing anything; any invalid offset/size or sector misalignment aborts the probe with `-1`. If validation succeeds, it performs a second pass that stops at `state->limit`, adds each partition by converting byte offsets and sizes into sectors, sets `ADDPART_FLAG_READONLY` when the node has `read-only`, and chooses a volume name from `label` or `name`.

## Dependencies
- Device-tree core (`linux/of.h`).
- Block-device helpers and generic partition support from `check.h`.
- `struct device_node` and `partition_meta_info`.

## Integration Points
- Couples block devices with firmware-described partition maps.
- Fills `state->parts[slot].info.volname` and `flags`, not just offset/size.
- Operates without touching on-disk data, so it can coexist with flash/firmware-style layouts.

## Risks
- Any malformed `reg` cell count or non-sector-aligned byte range aborts the entire fixed-partition probe.
- The parser assumes the disk device node itself carries the `fixed-partitions` compatibility, not a nested child container.
- Labels are copied from firmware properties without additional normalization beyond `strscpy`.

## Test/Build Signals
- Build requires OF support.
- Runtime testing should cover different address/size cell widths, read-only partitions, and misaligned `reg` values.
- A successful probe writes named partitions into the output buffer and sets partition flags without reading media sectors.
