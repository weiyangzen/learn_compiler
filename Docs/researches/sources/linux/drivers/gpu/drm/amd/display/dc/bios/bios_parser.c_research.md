# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/bios_parser.c

## Purpose

`bios_parser.c` implements the legacy ATOM BIOS parser behind the `dc_bios` interface. It is selected for ROM headers older than ATOM format/content revision 2.2, and exposes connector discovery, object relationships, I2C/HPD GPIO lookup, firmware and integrated-system information, spread-spectrum metadata, embedded panel timing, board layout data, and legacy command-table wrappers through a `dc_vbios_funcs` vtable.

## Important APIs/Data Structures

The public construction API is `bios_parser_create(struct bp_init_data *init, enum dce_version dce_version)`, which allocates `struct bios_parser`, initializes the base `struct dc_bios`, validates ATOM tables, and returns `&bp->base`. The per-instance state is defined in `bios_parser_types_internal.h`: `struct bios_parser` owns the `dc_bios` base, object-info table pointers, master data table pointer, command helper, command table, and flags.

The file fills a static `dc_vbios_funcs` table with parser callbacks such as `get_connectors_number`, `get_connector_id`, `get_src_obj`, `get_i2c_info`, `get_hpd_info`, `get_device_tag`, `get_firmware_info` indirectly through construction, `get_spread_spectrum_info`, `get_ss_entry_number`, `get_embedded_panel_info`, `get_gpio_pin_info`, `get_encoder_cap_info`, command wrappers, and `get_board_layout_info`.

The dominant BIOS structures are legacy ATOM types from `atom.h`: `ATOM_ROM_HEADER`, `ATOM_MASTER_DATA_TABLE`, `ATOM_OBJECT_HEADER`, `ATOM_OBJECT_HEADER_V3`, `ATOM_OBJECT_TABLE`, `ATOM_OBJECT`, object records such as `ATOM_I2C_RECORD`, `ATOM_HPD_INT_RECORD`, `ATOM_CONNECTOR_DEVICE_TAG_RECORD`, and data tables such as `FirmwareInfo`, `ASIC_InternalSS_Info`, `SS_Info`, `LCD_Info`, `LVDS_Info`, `GPIO_Pin_LUT`, `GPIO_I2C_Info`, and `IntegratedSystemInfo`.

## Control Flow

Creation starts in `bios_parser_create`, which allocates a parser and calls `bios_parser_construct`. Construction validates `init` and `init->bios`, sets `bp->base.funcs`, stores the BIOS pointer and computed BIOS size, reads the ROM header pointer via `GET_IMAGE`, rejects ATOM table revisions `>= 2.2`, locates the master data table, locates the object header, selects object-info layout v1.1 or v1.3, initializes command-table helpers, creates integrated info, and preloads firmware info validity.

Most accessor callbacks follow the same pattern: convert `struct dc_bios *` to `struct bios_parser *` with `BP_FROM_DCB`, validate output pointers, locate the relevant BIOS table through `DATA_TABLES(...)` and `GET_IMAGE`/`bios_get_image`, check table revisions and record sizes, then copy little-endian BIOS fields into DC-facing structures. Connector and encoder lookups walk object tables by BIOS object ID. Record readers iterate variable-length object records until `LAST_RECORD_TYPE` or a zero record size.

Firmware-info control flow dispatches by `FirmwareInfo` table revision: v1.4, v2.1, and v2.2. Spread-spectrum control flow dispatches between `ASIC_InternalSS_Info` v2.1/v3.1 and legacy `SS_Info`. Integrated info dispatches on integrated system info minor revisions 8 and 9 and then sorts display-clock voltage entries. Command APIs are thin wrappers that return failure/unsupported if the corresponding command-table function pointer is absent.

## Dependencies

This file depends on `dm_services.h` allocation, asserts, logging, and register helpers; ATOM BIOS definitions from `atom.h`; DC-facing ABI types from `dc_bios_types.h`; object and GPIO definitions; `command_table.h` and `command_table_helper.h` for legacy command execution; `bios_parser_helper.h` for image bounds checks and scratch-register helpers; `bios_parser_common.h` for BIOS-object-ID translation; and `bios_parser_interface.h` for the broader parser interface.

## Integration Points

The main integration point is the `dc_vbios_funcs` table installed into `bp->base.funcs`. Higher display-core code consumes the returned `dc_bios` through those callbacks and does not call most static helpers directly. `bios_parser_interface.c` falls back to this parser when `firmware_parser_create` fails. Command calls integrate with initialized legacy command-table helpers, while scratch-register callbacks route to shared helper functions. The parser also populates `dc_bios` cached fields such as `integrated_info` and `fw_info`.

## Risks

The parser handles raw BIOS offsets and variable-length records, so correctness relies on `bios_get_image` size checks and each caller's structure-size checks. Several paths trust table counts after reading only the header-sized portion of a variable array. Record iteration can fail badly if a corrupt table reports a nonzero but nonsensical record size; the code usually exits on failed `GET_IMAGE`, but does not always validate that the whole record payload fits before interpreting every field.

Version dispatch is intentionally narrow. Unsupported but close table revisions silently return `BP_RESULT_FAILURE`, `BP_RESULT_UNSUPPORTED`, `BP_RESULT_BADBIOSTABLE`, or zero counts depending on the path. Unit conversions are embedded at copy sites, mostly 10 KHz to KHz, and mistakes would propagate into clock programming decisions. Some helper paths call `BREAK_TO_DEBUGGER` for invalid IDs, which is useful during bring-up but can obscure graceful error handling in production paths.

Board-layout and embedded-panel parsing copy repeated arrays into fixed-size destination structures without local visible bounds checks against the destination array sizes. The legacy parser also exposes command-table operations that can touch hardware state; failures in command-table initialization or pointer selection become runtime `BP_RESULT_FAILURE`.

## Test/Build Signals

Build coverage requires the AMD DC display driver compilation path that includes legacy ATOM parser support. Useful targeted signals are successful construction for a pre-2.2 ATOM BIOS image, fallback from `dal_bios_parser_create`, connector enumeration, I2C/HPD lookup, firmware-info parsing for v1.4/v2.1/v2.2, spread-spectrum parsing for supported table versions, and command wrappers returning expected failure when command pointers are absent. Runtime test fixtures should include malformed offsets/record sizes because much of this file is defensive table walking.
