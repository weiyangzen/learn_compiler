# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-std.c

## Purpose

`pvrusb2-std.c` implements pvrusb2 video-standard string conversion. It maps V4L2 standard bitmasks to and from compact strings grouped by color system and modulation system, and reports which standard bits the driver considers usable.

## Important APIs and Data Structures

`struct std_name` maps a string token to a `v4l2_std_id` bitmask. `std_groups` contains color systems: PAL, NTSC, SECAM, and ATSC. `std_items` contains modulation/system tokens such as B, G, M, Mj, 443, 8VSB, and 16VSB.

Public functions are `pvr2_std_str_to_id`, `pvr2_std_id_to_str`, and `pvr2_std_get_usable`. Internal helper `find_std_name` searches token arrays by exact string length and bytes.

## Control Flow

Parsing alternates between color-system mode and modulation-token mode. It expects a group name followed by `-`, then one or more modulation tokens separated by `/`, with multiple groups separated by `;`. Each modulation mask is intersected with the current color-system mask; illegal combinations fail.

Formatting iterates each color group, then each modulation item, emitting `GROUP-item/item;GROUP-item` text for bits present in the input mask. The output is designed to be accepted by the parser.

## Dependencies

The file depends on `pvrusb2-std.h`, pvrusb2 debug definitions, kernel string helpers, and V4L2 standard bit definitions.

## Integration Points

`pvrusb2-hdw.c` uses these conversions for standard-mask controls, initialization logs, EEPROM/default-standard decisions, and dynamic standard bit names exposed through control APIs and sysfs.

## Risks

The parser is strict: unknown group names, unknown modulation names, missing separators, or impossible group/modulation intersections fail the whole conversion. Formatting emits only bits covered by the local group/item tables, so newly added V4L2 standard bits require updates here to be user-visible.

## Test and Build Signals

Useful tests include parser rejection cases, known PAL/NTSC/SECAM/ATSC examples, formatter/parser round trips, empty mask behavior, and verification that `pvr2_std_get_usable` matches all standards represented by the conversion tables.
