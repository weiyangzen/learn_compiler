# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/command_table_helper.h

## Purpose
`command_table_helper.h` declares the legacy command-table helper selection and shared translation helpers used by `command_table.c` and DCE-specific helper tables.

## Important APIs/Data Structures
The header includes DCE60, DCE80, DCE110, DCE112, and shared helper-struct declarations. It declares helper-table initialization plus conversions for controller ID, encoder mode, DIG control parameter assignment, reference clock source, transmitter, encoder ID, PHY ID, PHY clock source ID, and engine ID.

## Control Flow
There is no executable logic. The declarations describe the helper flow used at runtime: select a generation-specific `struct command_table_helper`, then use the function table and shared helper functions to convert Display Core enums into ATOM BIOS fields.

## Dependencies
It depends on per-DCE helper headers and `command_table_helper_struct.h`. It also exposes ATOM-specific types such as `DIG_ENCODER_CONTROL_PARAMETERS_V2`, so includers must have compatible legacy ATOM definitions available.

## Integration Points
The header is consumed by `command_table.c` and DCE helper implementations. It is the main bridge between parser command execution and architecture-specific translation tables.

## Risks
Because the header aggregates many generation-specific headers, changes to one helper table can ripple into broad rebuilds. Its declarations are legacy-ATOM-specific and should not be mixed with the firmware helper interface unless the translation differences are understood.

## Test/Build Signals
Compilation validates prototypes against `command_table_helper.c` and the per-DCE helper files. Runtime coverage is indirect through BIOS command execution on DCE6-DCE11.2 hardware.
