# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/dce80/command_table_helper_dce80.h

## Purpose
`command_table_helper_dce80.h` declares the DCE80 helper-table provider for legacy BIOS command-table setup.

## Important APIs/Data Structures
It forward-declares `struct command_table_helper` and exports `dal_cmd_tbl_helper_dce80_get_table(void)`.

## Control Flow
There is no executable control flow. The provider declaration lets common helper initialization select DCE80 translations for DCE8 hardware.

## Dependencies
The header is paired with `command_table_helper_dce80.c` and relies on common helper structure definitions supplied by includers.

## Integration Points
`command_table_helper.h` includes this declaration, and `command_table_helper.c` calls it for DCE8.0, DCE8.1, and DCE8.3.

## Risks
The static table returned by the provider must remain immutable. Its role is legacy-only; firmware parser paths should select helper2-compatible tables where needed.

## Test/Build Signals
Build coverage comes from compiling DCE80 helper support. Runtime signal is successful legacy BIOS command execution on DCE8 hardware.
