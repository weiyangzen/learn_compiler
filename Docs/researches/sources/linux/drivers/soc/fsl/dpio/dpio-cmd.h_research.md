# Research: sources/linux/drivers/soc/fsl/dpio/dpio-cmd.h

## Purpose
Defines DPAA2 Management Complex command IDs, command version encoding, and command/response payload layouts for DPIO objects.

## Important APIs/Data Structures
Important definitions include `DPIO_VER_MAJOR`, `DPIO_VER_MINOR`, `DPIO_CMD()`, command IDs such as `DPIO_CMDID_OPEN`, `DPIO_CMDID_GET_ATTR`, and structs `dpio_cmd_open`, `dpio_rsp_get_attr`, and `dpio_stashing_dest`.

## Control Flow
No runtime flow. The command API in `dpio.c` fills these structures into `struct fsl_mc_command` payloads and decodes responses.

## Dependencies
Uses little-endian integer types expected by the FSL MC command ABI.

## Integration Points
Shared by `dpio.c` and `dpio-driver.c` for DPIO open/reset/enable/attribute/stashing commands.

## Risks
Field layout is ABI-sensitive. Changing packing, endianness, command IDs, or version constants would break communication with MC firmware.

## Test/Build Signals
Successful DPIO probe exercises open/reset/get-attributes/enable/set-stashing commands using these encodings.
