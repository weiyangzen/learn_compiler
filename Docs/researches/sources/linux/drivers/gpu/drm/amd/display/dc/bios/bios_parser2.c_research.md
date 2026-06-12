# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/bios_parser2.c

## Purpose

`bios_parser2.c` implements the newer atomfirmware parser behind the same `dc_bios` interface used by the legacy parser. It accepts ATOM ROM header revisions 2.2 and newer, reads atomfirmware table layouts, and exposes connector, GPIO, HPD, firmware, spread-spectrum, integrated-system, VRAM, board-layout, display capability, LTTpr, connector capability, and golden-table data through `dc_vbios_funcs`.

## Important APIs/Data Structures

The public construction API is `firmware_parser_create(struct bp_init_data *init, enum dce_version dce_version)`. It allocates `struct bios_parser`, calls `bios_parser2_construct`, and returns `&bp->base` on success. The per-instance type is defined in `bios_parser_types_internal2.h` and contains a `dc_bios` base, `object_info_table` union for `display_object_info_table_v1_4`/`v1_5`, the atomfirmware master data table, command helpers, and the initialized command table.

The file installs a large `dc_vbios_funcs` vtable. Compared with the legacy parser it adds newer callbacks such as `pack_data_tables`, `get_atom_dc_golden_table`, `enable_lvtma_control`, `get_soc_bb_info`, `get_disp_connector_caps_info`, `get_lttpr_caps`, `get_lttpr_interop`, and `get_connector_speed_cap_info`.

Important BIOS-side structures come from `atomfirmware.h`: `atom_rom_header_v2_2`, `atom_master_data_table_v2_1`, `display_object_info_table_v1_4`, `display_object_info_table_v1_5`, `atom_display_object_path_v2`, `atom_display_object_path_v3`, `atom_gpio_pin_lut_v2_1`, `atom_display_controller_info_v4_x`, `atom_firmware_info_v3_x`, `atom_smu_info_v3_x/v4_0`, `atom_integrated_system_info_v1_11/v2_1/v2_2`, `atom_vram_info_header_v2_x/v3_0`, and `atom_umc_info_v4_0`.

## Control Flow

Construction in `bios_parser2_construct` validates `init`, stores the BIOS image and context, reads the ATOM ROM header pointer, requires ROM table revision `>= 2.2`, reads the master data table, locates the `displayobjectinfo` table, and supports object info table revisions 1.4 and 1.5. It initializes firmware command tables, creates integrated info, caches firmware info validity, and reads VRAM and SoC bounding-box info into the base `dc_bios`.

Connector enumeration counts display paths with nonzero encoder object IDs. Object lookups differ by table minor revision: v1.4 uses `atom_display_object_path_v2`, while v1.5 uses `atom_display_object_path_v3`. I2C and HPD lookup walk display-path record lists; generic IDs can map directly to a GPIO/I2C record. Device tags are taken directly from display-path records because newer BIOS no longer provides ACPI device values.

Firmware info dispatches on `firmwareinfo` table v3.1 through v3.5, with additional DCE and SMU table reads for reference clocks, boot clocks, GPU PLL values, and OEM I2C metadata. Spread-spectrum dispatches on `dce_info` v4.1 through v4.5, with some data coming from SMU or integrated info depending on revision and signal. Integrated info dispatches on v1.11/v1.12 and v2.1/v2.2/v2.3, logs and optionally forces external display path capabilities, then sorts voltage entries. VRAM info first prefers `umc_info` v4.0 and falls back to `vram_info` v2.3/v2.4/v2.5/v3.0.

## Dependencies

The file depends on atomfirmware definitions, DC BIOS interface types, graphics object control definitions, logger macros, command-table v2 support, command-table-helper v2 support, shared BIOS image/scratch helpers, and common BIOS-object-ID conversion. It also depends on configuration fields reachable through `dcb->ctx->dc->config`, including `force_bios_enable_lttpr` and `force_bios_fixed_vs`.

## Integration Points

`bios_parser_interface.c` calls `firmware_parser_create` first, making this the preferred parser for modern BIOS images. The vtable binds parser functionality to display-core consumers. Command wrappers call into `dal_firmware_parser_init_cmd_tbl`-initialized command functions. LTTpr, connector-speed, connector-capability, board-layout, VRAM, SoC bounding-box, and golden-table fields feed later display initialization and link-training decisions.

## Risks

Several functions use `static enum bp_result result` locals in paths that are logically per-call. Those static locals can retain previous results and are not thread-local, which is risky if the parser is used concurrently or after a previous successful call. Some feature paths are TODO or stubs: `bios_parser_get_ss_entry_number` always returns 1, `bios_parser_pack_data_tables` always returns 0 because alignment is unresolved, and `get_gpio_i2c_info` only fills a subset of GPIO register fields for the newer GPIO pin LUT path.

Revision-specific handling is broad but uneven. v1.5 object paths have separate connector-capability, speed, HPD, and board-layout logic; some v1.4-oriented helpers are still called by APIs that may be used on v1.5 unless guarded. Forced config overrides for LTTpr and fixed voltage swing deliberately modify parsed capabilities, so tests must distinguish BIOS data from driver-forced data.

The parser reads many variable-length records and table arrays from raw offsets. It performs header and minimum-size checks in many places, but several loops trust counts from BIOS structures when filling fixed destination arrays. There is also an apparent incomplete assignment in the visible `get_integrated_info_v2_2` section for `edp1_info.edp_bootup_bl_level`, which is a build-critical signal if present in this source snapshot.

## Test/Build Signals

Critical build signals include successful compilation of this file with the atomfirmware headers and no syntax errors in integrated-info copy code. Runtime or fixture tests should cover ROM header revision acceptance/rejection, object table v1.4 and v1.5 paths, firmware info v3.1/v3.2-v3.3/v3.4/v3.5, DCE info v4.1-v4.5, UMC and VRAM fallback parsing, connector speed records, LTTpr flags with and without forced config, and golden-table extraction for DCE v4.4.
