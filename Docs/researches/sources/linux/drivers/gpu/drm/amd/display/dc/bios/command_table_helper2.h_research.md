# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/command_table_helper2.h

## Purpose
`command_table_helper2.h` declares helper selection and shared translation routines for the ATOM firmware parser command-table layer.

## Important APIs/Data Structures
The header includes DCE60, DCE80, DCE110, DCE112 helper2, and `command_table_helper_struct.h`. It declares `dal_bios_parser_init_cmd_tbl_helper2` and firmware-specific conversion helpers for controller IDs, encoder modes, reference clock sources, transmitters, and encoder IDs.

## Control Flow
The header itself has no executable flow. Its declarations support the runtime sequence in which the parser selects a `struct command_table_helper` for the current DCE/DCN version, then uses conversion helpers while building firmware command parameter blocks.

## Dependencies
It depends on both legacy generation helper headers and `dce112/command_table_helper2_dce112.h`, reflecting that newer firmware paths still reuse some legacy helper tables for older ASICs. Type definitions are expected from BIOS parser headers included by consumers.

## Integration Points
`command_table2.c` includes this header to access helper-table selection and common mapping functions. The DCE112 helper2 implementation includes it to bind shared firmware conversion functions into its table.

## Risks
The helper2 interface shares `struct command_table_helper` with the legacy helper path but uses different mapping routines. Accidentally installing legacy helpers for DCN-era firmware paths can produce wrong ATOM firmware constants.

## Test/Build Signals
Compilation validates declaration consistency with `command_table_helper2.c` and DCE112 helper2. Runtime validation is tied to firmware command execution on DCE11.2 and later hardware.
