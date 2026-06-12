# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/dce112/command_table_helper2_dce112.c

## Purpose
`command_table_helper2_dce112.c` supplies the DCE112/DCN firmware-parser helper map. It adapts the DCE112 transmitter v6 and clock mappings to the helper2 shared conversion functions.

## Important APIs/Data Structures
The exported provider is `dal_cmd_tbl_helper_dce112_get_table2(void)`. Its static `struct command_table_helper` maps controller IDs and encoder IDs through helper2 functions, maps encoder mode through `dal_cmd_table_helper_encoder_mode_bp_to_atom2`, and provides local signal, HPD, clock-source, encoder-action, power-gating, DCE-clock-type, and transmitter-color-depth conversions.

## Control Flow
Local switch statements translate Display Core values to ATOM transmitter v6 constants, combo PHY PLL constants, `ATOM_GCK_DFS`, `ATOM_DP_DTO`, stream setup actions, and deep-color ratios. DIG encoder selection always returns zero because front-end selection is programmed elsewhere. The provider returns the populated static table to the firmware helper selector.

## Dependencies
The file includes `dm_services.h`, legacy `atom.h`, `bios_parser_types.h`, `../command_table_helper.h`, and `../command_table_helper2.h`. It depends on shared `engine_bp_to_atom`, `phy_id_to_atom`, `clock_source_id_to_atom_phy_clk_src_id`, and helper2 conversion functions.

## Integration Points
`dal_bios_parser_init_cmd_tbl_helper2` selects this table for DCE11.2, DCE12.x, and DCN versions. `command_table2.c` uses it when building ATOM firmware command parameters and DMUB-related command payloads.

## Risks
This table intentionally uses helper2 controller/encoder conversions, which differ from legacy behavior for underlay and virtual encoders. Clock source support is limited to combo PHY/display PLL, DFS, VCE, and DP DTO sources; unsupported values return failure without assigning a valid PLL. Color-depth mapping must match pixel-clock v7 expectations.

## Test/Build Signals
Compilation validates the helper2 table against `struct command_table_helper`. Runtime coverage should include DCE112/DCN firmware command paths for transmitter v6, DP MST, combo PHY PLLs, display/DPREF clock programming, and HDMI deep-color ratios.
