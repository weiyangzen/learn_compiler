# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/command_table_helper_struct.h

## Purpose
`command_table_helper_struct.h` defines the common helper function-table structure used by both legacy and firmware BIOS command-table implementations.

## Important APIs/Data Structures
The central structure is `struct command_table_helper`. It contains function pointers for translating controller IDs, encoder actions, encoder modes, engines, clock sources, transmitters, encoder IDs, PHY IDs, signal modes, HPD selections, DIG encoder selections, display power-gating actions, DCE clock types, and transmitter color depth. It also includes an optional `assign_control_parameter` hook for legacy DIG encoder parameter blocks.

## Control Flow
There is no executable control flow. Runtime behavior is determined by which DCE-specific source file returns a populated `const struct command_table_helper`. Missing hooks are represented by NULL function pointers in generations that do not need that translation.

## Dependencies
The header includes DCE80, DCE110, and DCE112 helper headers and forward-declares `_DIG_ENCODER_CONTROL_PARAMETERS_V2`. It relies on BIOS parser enum and parameter types being visible to consumers.

## Integration Points
Both `command_table.c` and `command_table2.c` use this structure through the selected helper table. The per-DCE helper implementations populate this table with generation-specific ATOM constants while reusing shared functions for common mappings.

## Risks
The shared structure spans legacy and firmware needs, so not every member is valid in every path. Callers must know which hooks can be NULL for a selected generation. Adding a new helper field requires updating all static helper tables to avoid accidental NULL behavior.

## Test/Build Signals
Build failures in DCE helper files are the main signal for structure changes. Runtime coverage should exercise helper-table members used by each command-table revision and confirm NULL members are not called on unsupported paths.
