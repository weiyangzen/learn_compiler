# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/dce112/command_table_helper_dce112.c

## Purpose
`command_table_helper_dce112.c` supplies the legacy DCE112 command-table helper map. It handles transmitter v6, combo PHY/display PLL clock sources, stream setup actions, DCE clock type mapping, and transmitter color depth for the legacy command-table path.

## Important APIs/Data Structures
The exported provider is `dal_cmd_tbl_helper_dce112_get_table(void)`. The static helper table contains local DCE112 converters plus shared legacy converters for controller ID, engine ID, PHY ID, encoder ID, and encoder mode.

## Control Flow
Local switch statements map signal types to ATOM transmitter v6 DIG modes, HPD IDs to v6 HPD fields, clock sources to combo PHY/display PLL or DP DTO constants, encoder actions to ATOM actions, power-gating actions to ATOM pipe actions, DCE clock types to firmware clock type constants, and transmitter color depth to pixel-clock v7 deep-color ratios. The provider returns the static table unchanged.

## Dependencies
The file includes `dm_services.h`, `atom.h`, `bios_parser_types.h`, and `../command_table_helper.h`. It relies on shared legacy helper functions declared by the common helper header.

## Integration Points
`dal_bios_parser_init_cmd_tbl_helper` selects this table for DCE11.2 and DCE11.22 in legacy BIOS parser paths. `command_table.c` uses its mappings for set-DCE-clock, transmitter v6, pixel-clock v7, and power-gating command parameters.

## Risks
The table is visually close to `command_table_helper2_dce112.c` but uses legacy shared mappings, not helper2 mappings. Confusing the two can alter controller and encoder object IDs. Unsupported DCE clock types assert but still return `true`, so callers may not see a hard error.

## Test/Build Signals
Build coverage comes from legacy BIOS helper compilation. Runtime signals require DCE11.2 legacy command-table paths for display/DPREF clocks, transmitter modes, HPD routing, and deep-color pixel clock programming.
