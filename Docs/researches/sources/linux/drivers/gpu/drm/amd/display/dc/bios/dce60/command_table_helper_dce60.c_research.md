# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/dce60/command_table_helper_dce60.c

## Purpose
`command_table_helper_dce60.c` provides the DCE6 legacy helper table for Southern Islands-era ATOM command execution. It maps Display Core enums to ATOM transmitter v5, DIG encoder, PLL, HPD, and power-gating constants.

## Important APIs/Data Structures
The exported provider is `dal_cmd_tbl_helper_dce60_get_table(void)`. The static `struct command_table_helper` includes local mappings for encoder action, clock source, signal type, HPD, DIG encoder selection, and display power-gating action, plus shared legacy mappings for controller, engine, PHY, transmitter, encoder ID, encoder mode, and DIG control parameter assignment.

## Control Flow
Each mapping helper uses a switch statement over the incoming DC enum. The DIG encoder selector maps DIGA through DIGG to ATOM transmitter v5 selection bits, defaulting to DIGA for unknown values. The table provider returns a static const table with the DCE6-compatible function pointers.

## Dependencies
The file includes `dm_services.h`, legacy `atom.h`, graphics object ID/defs headers, `bios_parser_types.h`, and `../command_table_helper.h`.

## Integration Points
The common helper selector chooses this table for DCE6.0/6.1/6.4 only when `CONFIG_DRM_AMD_DC_SI` is enabled. `command_table.c` uses the table for legacy DIG encoder and transmitter command construction.

## Risks
DCE6 support is build-configuration-gated, so code paths can be uncompiled in common builds. Unknown DIG engines default to DIGA and unsupported clock sources can return false after partially assigning invalid PLL values. These behaviors can make invalid routing hard to diagnose without debug assertions.

## Test/Build Signals
Build coverage requires enabling `CONFIG_DRM_AMD_DC_SI`. Runtime validation requires Southern Islands hardware/VBIOS coverage for DIG encoder setup, HPD routing, transmitter programming, and PLL selection.
