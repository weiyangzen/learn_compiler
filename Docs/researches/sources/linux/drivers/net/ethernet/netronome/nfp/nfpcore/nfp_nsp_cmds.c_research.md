# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nsp_cmds.c

## Purpose
This file implements small higher-level NSP commands for identification and hardware monitor sensor reads. It converts wire-format NSP buffers into host-facing structures.

## Important APIs/Data Structures
Private wire structs are `struct nsp_identify` and `struct nfp_sensors`. Public APIs implemented here are `__nfp_nsp_identify()` and `nfp_hwmon_read_sensor()`.

## Control Flow
`__nfp_nsp_identify()` checks ABI minor version, reads identify data through `nfp_nsp_read_identify()`, allocates a public `struct nfp_nsp_identify`, converts little-endian fields, and returns it. `nfp_hwmon_read_sensor()` opens NSP, reads a sensor mask, closes NSP, then selects the requested converted value.

## Dependencies
It depends on NSP base APIs from `nfp_nsp.c`, logging through `nfp.h`/CPP helpers, Linux allocation, and the sensor/identify declarations from `nfp_nsp.h`.

## Integration Points
Hardware monitor and diagnostics code can call `nfp_hwmon_read_sensor()`. Device information/reporting paths can call `__nfp_nsp_identify()` when an already-open NSP handle is available.

## Risks
Older NSP ABI versions return NULL for identify support. Sensor reads map the same raw buffer to multiple sensor IDs, so enum ordering and firmware layout must remain synchronized.

## Test/Build Signals
Runtime signals include `reading bsp version failed` for identify failures and errno returns from sensor reads. Successful sensor values and non-NULL identify data validate integration.
