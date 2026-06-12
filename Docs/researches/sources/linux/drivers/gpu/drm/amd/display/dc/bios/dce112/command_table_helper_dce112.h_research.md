# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/dce112/command_table_helper_dce112.h

## Purpose
`command_table_helper_dce112.h` declares the legacy DCE112 helper-table provider.

## Important APIs/Data Structures
It forward-declares `struct command_table_helper` and exports `dal_cmd_tbl_helper_dce112_get_table(void)`.

## Control Flow
The header has no executable flow. It is used by common helper selection to obtain the DCE112 translation table for legacy command-table execution.

## Dependencies
The header is paired with `command_table_helper_dce112.c` and depends on consumers including the common helper structure.

## Integration Points
`command_table_helper_struct.h` and `command_table_helper.h` include this provider declaration. `command_table_helper.c` selects it for DCE11.2/DCE11.22 legacy paths.

## Risks
It is easy to confuse with `command_table_helper2_dce112.h`; the two providers serve different parser generations. Keeping the names distinct is important for correct firmware versus legacy mapping behavior.

## Test/Build Signals
Compilation validates the declaration against the implementation. Runtime coverage is indirect through DCE112 legacy BIOS command execution.
