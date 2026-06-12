# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/bios_parser_types_internal2.h

## Purpose

`bios_parser_types_internal2.h` defines the private data structures for the newer atomfirmware BIOS parser. It parallels the legacy internal header but swaps in atomfirmware table types and the newer master data table layout.

## Important APIs/Data Structures

`struct atom_data_revision` stores parsed table major/minor revision. `struct object_info_table` stores that revision plus a union of `struct display_object_info_table_v1_4 *v1_4` and `struct display_object_info_table_v1_5 *v1_5`.

`enum spread_spectrum_id` repeats local spread-spectrum IDs used by parser code. `struct bios_parser` embeds `struct dc_bios base`, object-info table state, object table offset, `struct atom_master_data_table_v2_1 *master_data_tbl`, helper pointers, `struct cmd_tbl cmd_tbl`, and `bool remap_device_tags`. `BP_FROM_DCB(dc_bios)` converts from the public base pointer to this concrete parser.

## Control Flow

There is no executable code in the header. It enables the vtable callbacks in `bios_parser2.c` to recover parser-private state and branch on display object info table minor revision 4 or 5.

## Dependencies

The header includes `dc_bios_types.h` and `bios_parser_helper.h`. It relies on atomfirmware display object table and master data table types being visible in the translation unit that includes it, as `bios_parser2.c` includes `atomfirmware.h` before this header.

## Integration Points

`bios_parser2.c` uses this structure as its allocation target and returns `&bp->base` to generic DC BIOS consumers. The object-info union is central to v1.4/v1.5 display path differences, including connector enumeration, HPD/I2C records, capabilities, connector speed records, and board layout.

## Risks

This header defines type names that collide with the legacy internal header if both are included in one translation unit. The include-order dependency for atomfirmware types also makes it less self-contained. As with the legacy union, correctness depends on construction setting the right union member and all callbacks respecting `object_info_tbl.revision.minor`.

## Test/Build Signals

Successful compilation of `bios_parser2.c` confirms atomfirmware type visibility and structure layout use. Runtime parser construction for display object info table v1.4 and v1.5 should populate the correct union member and exercise callbacks through `BP_FROM_DCB`.
