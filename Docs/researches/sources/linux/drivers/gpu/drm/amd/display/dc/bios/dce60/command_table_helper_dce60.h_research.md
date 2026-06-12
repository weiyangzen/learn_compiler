# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/dce60/command_table_helper_dce60.h

## Purpose
`command_table_helper_dce60.h` declares the DCE60 helper-table provider for legacy command-table support.

## Important APIs/Data Structures
It forward-declares `struct command_table_helper` and exports `dal_cmd_tbl_helper_dce60_get_table(void)`.

## Control Flow
The header contains no executable logic. It allows common helper initialization to retrieve the DCE60 table when SI support is compiled in.

## Dependencies
The header is paired with `command_table_helper_dce60.c` and expects the common helper structure to be defined by consumers.

## Integration Points
`command_table_helper.h` includes this header. `command_table_helper.c` calls the provider for DCE6 versions under `CONFIG_DRM_AMD_DC_SI`.

## Risks
If SI support is disabled, references must remain guarded consistently. A mismatch between header availability and build guards would break DCE6 builds.

## Test/Build Signals
Compilation with `CONFIG_DRM_AMD_DC_SI` is the main signal. Runtime confidence comes from legacy command execution on DCE6 hardware.
