# Research: sources/linux/include/linux/fsi-sbefifo.h

## Purpose
`fsi-sbefifo.h` declares the SBEFIFO FSI client interface used to submit SBE commands and parse command status.

## Important APIs/Data Structures
It defines SBEFIFO command IDs for OCC SRAM put/get and SBE FFDC retrieval: `SBEFIFO_CMD_PUT_OCC_SRAM`, `SBEFIFO_CMD_GET_OCC_SRAM`, and `SBEFIFO_CMD_GET_SBE_FFDC`. `SBEFIFO_MAX_FFDC_SIZE` caps FFDC payloads. APIs are `sbefifo_submit()` and `sbefifo_parse_status()`.

## Control Flow
Callers submit a big-endian command word stream to a device, receive a big-endian response buffer and length, then parse command status and returned data length.

## Dependencies
It forward-declares `struct device` and uses `__be32`, `u16`, and `size_t` types supplied by included kernel type headers in users.

## Integration Points
FSI SBEFIFO clients, OCC access paths, and firmware diagnostic retrieval code depend on this API.

## Risks
Command and response buffers are big-endian word streams; byte-order mistakes break firmware protocol. FFDC responses can be large, so buffer sizing must honor `SBEFIFO_MAX_FFDC_SIZE`.

## Test/Build Signals
Build clients using SBEFIFO, exercise OCC SRAM commands, parse both successful and failed status responses, and test FFDC maximum sizing.
