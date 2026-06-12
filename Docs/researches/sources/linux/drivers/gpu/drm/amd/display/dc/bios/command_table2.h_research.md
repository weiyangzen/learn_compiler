# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/command_table2.h

## Purpose
`command_table2.h` declares the firmware-parser command table used by newer ATOM firmware paths. It is the public callback contract implemented by `command_table2.c`.

## Important APIs/Data Structures
The header defines `struct cmd_tbl` for firmware parser users. Its callbacks overlap with the legacy table but omit some older DAC/load-detection/source-selection operations and add `get_smu_clock_info` and `enable_lvtma_control`. The exported initializer is `dal_firmware_parser_init_cmd_tbl(struct bios_parser *bp)`.

## Control Flow
The header contains no executable logic. Construction code installs callback implementations after checking firmware table revisions, and parser consumers invoke the installed operations through the BIOS parser.

## Dependencies
It forward-declares `struct bios_parser` and `struct bp_encoder_control` and relies on including translation units to provide the required enum and parameter type definitions. It is coupled to `command_table2.c` and `bios_parser_types_internal2.h` users.

## Integration Points
The table forms the firmware-side equivalent of `command_table.h` for modern DCE/DCN BIOS parsing. Callers use it through the parser or `dc_bios` function layer rather than calling revision-specific firmware functions directly.

## Risks
The tag name `struct cmd_tbl` duplicates the legacy header but with different fields and signatures, especially DAC encoder control and the added SMU/LVTMA hooks. Including the wrong header in a parser implementation can create ABI confusion. Callers also need to tolerate unsupported callbacks or fallback behavior.

## Test/Build Signals
Compilation of firmware-parser paths is the primary build signal. Runtime confidence depends on hardware/firmware coverage of the added command-table members, especially SMU clock information and panel power sequencing.
