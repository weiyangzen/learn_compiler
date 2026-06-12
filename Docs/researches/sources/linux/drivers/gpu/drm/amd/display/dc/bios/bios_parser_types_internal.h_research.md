# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/bios_parser_types_internal.h

## Purpose

`bios_parser_types_internal.h` defines the private data structures for the legacy ATOM BIOS parser. It is not a public display-core ABI; it exists so legacy parser and helper code can share the concrete `struct bios_parser` layout.

## Important APIs/Data Structures

`struct atom_data_revision` stores major/minor table revisions. `struct object_info_table` stores the object table revision plus a union of legacy `ATOM_OBJECT_HEADER *v1_1` and `ATOM_OBJECT_HEADER_V3 *v1_3` views.

`enum spread_spectrum_id` defines local spread-spectrum IDs for unknown, DP1, DP2, and LV link frequencies. `struct bios_parser` embeds `struct dc_bios base`, object-info state, `object_info_tbl_offset`, `ATOM_MASTER_DATA_TABLE *master_data_tbl`, optional helper pointers, `struct cmd_tbl cmd_tbl`, and `bool remap_device_tags`. `BP_FROM_DCB(dc_bios)` converts a `dc_bios *` back to the containing legacy parser.

## Control Flow

The header has no executable flow, but it shapes parser control flow by allowing callback implementations to recover parser-private state from the public `dc_bios` pointer and select the correct object table view based on stored revision.

## Dependencies

It includes `dc_bios_types.h` for public BIOS/DC structures and `bios_parser_helper.h` for helper declarations and macros. It depends on legacy ATOM types and command-table types being available through that include environment.

## Integration Points

`bios_parser.c` uses this header throughout. `bios_parser_helper.c` also includes it, coupling shared helper implementation to the legacy parser type environment. The embedded `dc_bios base` is the bridge between parser-private state and higher-level consumers that only hold `struct dc_bios *`.

## Risks

The type names `struct atom_data_revision`, `struct object_info_table`, and `struct bios_parser` are also defined in the separate internal2 header for the newer parser. They are safe only because the two parser implementations are separate translation units and should not include both internal type headers together. The union requires callers to honor the stored revision; using the wrong member would reinterpret incompatible table layouts.

## Test/Build Signals

Compilation of `bios_parser.c` validates that all referenced legacy ATOM and command-table types are available. Runtime construction should set the correct union member for object table v1.1 or v1.3, and callback tests should exercise `BP_FROM_DCB` through the vtable paths.
