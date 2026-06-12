# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/dce112/command_table_helper2_dce112.h

## Purpose
`command_table_helper2_dce112.h` declares the DCE112 helper-table provider for the newer firmware-parser helper path.

## Important APIs/Data Structures
It forward-declares `struct command_table_helper` and exports `dal_cmd_tbl_helper_dce112_get_table2(void)`.

## Control Flow
There is no executable logic. The common helper2 selector calls the declared provider when DCE11.2, DCE12, or DCN firmware paths need a command helper table.

## Dependencies
The header is paired with `command_table_helper2_dce112.c` and expects consumers to use the shared `struct command_table_helper` definition.

## Integration Points
`command_table_helper2.h` includes this header, and `command_table_helper2.c` calls the provider during helper-table initialization for modern firmware parser paths.

## Risks
The similar legacy provider `dal_cmd_tbl_helper_dce112_get_table` has a different name and different shared helper functions. Using the wrong provider changes controller and encoder ID translation semantics.

## Test/Build Signals
Build coverage comes from firmware parser helper compilation. Runtime confidence comes from successful command-table2 execution on DCE112/DCN firmware paths.
