# Research: sources/linux/drivers/fsi/fsi-occ.c

## Purpose
This platform driver exposes POWER On-Chip Controller command access over an SBEFIFO parent. It provides a miscdevice for userspace OCC commands and an exported `fsi_occ_submit()` helper for in-kernel clients.

## Important APIs/Data Structures
`struct occ` stores parent devices, miscdevice, buffers, OCC index, platform-hwmon state, version, sequence number, and lock. `struct occ_response` models the OCC response header/data/checksum. `struct occ_client` tracks per-open read buffer state. SRAM constants differ for P9 and P10.

## Control Flow
Probe allocates the OCC buffer, derives version and index, registers `/dev/occN`, and creates an `occ-hwmon` child from OF or platform registration. Userspace writes stage OCC command data and calls `fsi_occ_submit()`, then reads the saved response. `fsi_occ_submit()` assigns a nonzero sequence number, computes checksum, writes command SRAM through SBEFIFO, triggers OCC attention, polls response header until sequence/type/status are ready, fetches the full response, verifies checksum, and returns the response length.

## Dependencies
The driver depends on SBEFIFO exports (`sbefifo_submit()` and `sbefifo_parse_status()`), FSI OCC UAPI/status constants from headers, miscdevice APIs, platform/OF child creation, IDA allocation, kvmalloc buffers, and unaligned big-endian helpers.

## Integration Points
It binds to `ibm,p9-occ` and `ibm,p10-occ` platform children, typically created under an SBEFIFO FSI device. It exports `fsi_occ_submit()` and creates child hwmon devices for sensor integration.

## Risks
OCC SRAM commands are version-specific and length-sensitive. Sequence/checksum handling is centralized and overwrites user sequence bytes. Timeouts, FFDC capture, and buffer-size checks must be correct to avoid stale responses or truncated data. Remove nulls the shared buffer under lock to block later submissions.

## Test/Build Signals
Runtime signals include miscdevice registration, successful SBEFIFO SRAM put/get/status parsing, attention trigger response, checksum success, nonzero response length, and child hwmon creation.
