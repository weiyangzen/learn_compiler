# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/dce110/command_table_helper_dce110.c

## Purpose
`command_table_helper_dce110.c` supplies the DCE10/DCE11 legacy command-table helper map. It translates Display Core enums into ATOM transmitter v5 and DCE11-era clock/encoder constants.

## Important APIs/Data Structures
The exported provider is `dal_cmd_tbl_helper_dce110_get_table(void)`, which returns a static `struct command_table_helper`. Local translation helpers cover signal type to ATOM DIG mode, HPD select, DIG encoder select, clock source to ATOM PLL, encoder action, and display power-gating action.

## Control Flow
Each local helper is a switch over a Display Core enum and returns the matching ATOM value. `dig_encoder_sel_to_atom` intentionally returns zero for all engines because post-DCE80 hardware programs DIG front-end selection elsewhere. The final static table combines these generation-specific helpers with shared legacy mappings from `command_table_helper.c`.

## Dependencies
The file includes `dm_services.h`, legacy `atom.h`, `bios_parser_types.h`, and `../command_table_helper.h`. It depends on shared functions such as `dal_cmd_table_helper_controller_id_to_atom`, `engine_bp_to_atom`, `phy_id_to_atom`, and `clock_source_id_to_atom_phy_clk_src_id`.

## Integration Points
`dal_bios_parser_init_cmd_tbl_helper` selects this table for DCE10 and DCE11. `command_table.c` then uses the table while building legacy BIOS command parameters for encoder, transmitter, clock, and power-gating operations.

## Risks
Clock source mapping encodes DFS as `ATOM_EXT_PLL1` and VCE/DP_DTO as invalid PLLs, which is specific to this legacy command interface. The null `assign_control_parameter`, transmitter, and ref-clock hooks mean callers must use paths that do not require the older DIG v2 parameter assignment semantics.

## Test/Build Signals
Compilation of DCE110 BIOS helper support validates the table shape. Runtime validation requires DCE10/DCE11 hardware exercising transmitter v5 modes, HPD selection, clock source mapping, and power gating.
