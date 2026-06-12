# Research: sources/linux/block/partitions/ultrix.c

## Purpose
Parses Ultrix disklabels located near the end of the boot area and exposes up to eight Ultrix partitions.

## Important APIs/Data Structures
- `ultrix_partition(struct parsed_partitions *state)`: only exported scanner.
- Local `struct ultrix_disklabel` with `pt_magic`, `pt_valid`, and eight `pt_info` entries.
- Constants `PT_MAGIC` and `PT_VALID`.

## Control Flow
The parser reads the sector that contains the Ultrix disklabel at the end of the first 16 KiB region, then points to the label at the tail of that sector. If `pt_magic` and `pt_valid` match expected constants, it iterates all eight entries and publishes each non-zero partition using its stored block offset and length. Otherwise it returns `0` so another parser may claim the disk.

## Dependencies
- `check.h` for sector reads and partition publication.
- Relies on a fixed label location rather than a more discoverable header search.

## Integration Points
- Simple alternative scanner for older Ultrix-formatted media.
- Uses only the common `parsed_partitions` interface.

## Risks
- Hard-coded label placement means variant or relocated Ultrix labels will not be found.
- There is no extra integrity check beyond magic and valid flag.
- The code does not explicitly enforce `state->limit`, assuming eight entries fit typical limits.

## Test/Build Signals
- Very small build footprint.
- Runtime tests should verify correct offset math for the embedded end-of-sector label and handling of invalid magic/valid bits.
