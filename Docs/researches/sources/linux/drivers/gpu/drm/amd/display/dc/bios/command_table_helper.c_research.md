# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/command_table_helper.c

## Purpose
`command_table_helper.c` provides shared legacy helper functions that translate Display Core enums into legacy ATOM BIOS constants. It also selects the per-DCE helper function table for older BIOS command-table execution.

## Important APIs/Data Structures
Important exports include `dal_bios_parser_init_cmd_tbl_helper`, `dal_cmd_table_helper_controller_id_to_atom`, `dal_cmd_table_helper_transmitter_bp_to_atom`, `dal_cmd_table_helper_encoder_mode_bp_to_atom`, `dal_cmd_table_helper_assign_control_parameter`, `dal_cmd_table_helper_clock_source_id_to_ref_clk_src`, `dal_cmd_table_helper_encoder_id_to_atom`, `phy_id_to_atom`, `clock_source_id_to_atom_phy_clk_src_id`, and `engine_bp_to_atom`. These functions feed `struct command_table_helper`.

## Control Flow
Initialization switches on `enum dce_version` to return DCE60, DCE80, DCE110, or DCE112 helper tables, with DCE60 gated by `CONFIG_DRM_AMD_DC_SI`. Translation functions are mostly switch statements that validate pointers, map known IDs to ATOM constants, and trigger debug assertions on unsupported values. `dal_cmd_table_helper_assign_control_parameter` fills the legacy `DIG_ENCODER_CONTROL_PARAMETERS_V2` structure, including transmitter select, link select, action, pixel clock, mode, and lane count.

## Dependencies
The file depends on `dm_services.h`, legacy `atom.h`, `bios_parser_types.h`, and `command_table_helper.h`. It calls per-generation helper-table providers declared by DCE-specific helper headers.

## Integration Points
`command_table.c` calls these helpers through `bp->cmd_helper` to prepare BIOS command parameters. Per-DCE helper files reuse the shared translation functions in their function tables and override only generation-specific mappings.

## Risks
Unsupported enum values often map to default constants after a debug break, which can mask invalid state in release builds. Some mappings are hardware-generation-sensitive; using a helper table for the wrong DCE generation can select the wrong PLL, transmitter, or encoder mode. The duplicate `ENCODER_ID_INTERNAL_HDMI` case is harmless but signals legacy maintenance risk.

## Test/Build Signals
Build coverage comes from compiling the legacy BIOS parser and all selected DCE helper objects. Runtime validation should cover DCE version selection and representative mappings for controller, transmitter, clock source, encoder, and engine IDs.
