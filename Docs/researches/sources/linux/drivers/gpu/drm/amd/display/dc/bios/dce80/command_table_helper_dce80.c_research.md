# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/dce80/command_table_helper_dce80.c

## Purpose
`command_table_helper_dce80.c` provides the DCE8 legacy helper table. It is nearly parallel to the DCE60 helper but is selected for DCE8.0/8.1/8.3 ASICs.

## Important APIs/Data Structures
The exported provider is `dal_cmd_tbl_helper_dce80_get_table(void)`. The static `struct command_table_helper` supplies DCE8 mappings for encoder action, clock source, signal DIG mode, HPD select, DIG encoder select, and display power-gating action, while reusing shared legacy helper functions for common conversions.

## Control Flow
Mapping helpers switch on Display Core enums and return ATOM transmitter v5 constants. DIG encoder selection maps DIGA-DIGG to ATOM v5 selection bits. The provider returns the static helper table for use by legacy BIOS command construction.

## Dependencies
The file includes `dm_services.h`, `atom.h`, graphics object ID/defs headers, `bios_parser_types.h`, and `../command_table_helper.h`.

## Integration Points
`dal_bios_parser_init_cmd_tbl_helper` selects this table for DCE8 versions. `command_table.c` uses it to encode transmitter, encoder, clock, HPD, and power-gating command parameters.

## Risks
Because this file mirrors DCE60, changes can accidentally diverge or be applied to one generation only. Unknown DIG engines default to DIGA, and unsupported clock sources return false after invalid defaults, so incorrect upstream enums may not always fail loudly in production builds.

## Test/Build Signals
Compilation of legacy DCE8 display support validates the helper. Runtime testing should cover DCE8 BIOS command execution for DP/HDMI/DVI/LVDS modes, HPD selection, and PLL routing.
