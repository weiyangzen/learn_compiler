# Research: sources/linux/drivers/soc/fsl/dpio/dpio.c

## Purpose
Implements the DPAA2 DPIO Management Complex command API: open, close, enable, disable, reset, get attributes, set stashing destination, and get API version.

## Important APIs/Data Structures
Functions operate on `struct fsl_mc_io`, command flags, object token, and command payloads from `dpio-cmd.h`. `struct dpio_attr` receives decoded portal offsets, portal ID, channel mode, priorities, QBMan version, and clock.

## Control Flow
Each API initializes `struct fsl_mc_command`, encodes a header with the proper command ID/token, fills payload fields when needed, calls `mc_send_command()`, and decodes response payload or token values.

## Dependencies
Depends on the FSL MC command ABI and helper functions such as `mc_encode_cmd_header()` and `mc_cmd_hdr_read_token()`.

## Integration Points
`dpio-driver.c` uses these APIs during probe/remove. The returned attributes drive QBMan portal mapping and `dpaa2_io_desc` initialization.

## Risks
Command payload layouts must match MC firmware. Most APIs simply propagate MC errors; probe callers must perform cleanup on partial failure.

## Test/Build Signals
DPIO probe is the primary integration test: open, reset, get attributes, enable, optional stashing, disable, and close should all succeed against MC firmware.
