# Research: sources/linux/drivers/char/xilinx_hwicap/buffer_icap.c

## Purpose
Implements the BRAM-buffered HWICAP backend. It moves configuration words between system memory and a small on-core BRAM staging area, then triggers configuration or readback operations through memory-mapped control registers.

## Important APIs/Data Structures
- Register helpers such as `buffer_icap_set_size()`, `buffer_icap_set_offset()`, `buffer_icap_set_rnc()`, and BRAM accessors.
- `buffer_icap_device_write()` / `buffer_icap_device_read()`: low-level transfer launchers that poll the device done bit.
- `buffer_icap_set_configuration()` / `buffer_icap_get_configuration()`: exported backend methods used by the frontend driver config table.
- `buffer_icap_get_status()` and `buffer_icap_reset()`: status and reset hooks required by `struct hwicap_driver_config`.

## Control Flow
Write operations iterate over the caller’s word array, fill the BRAM staging window up to `XHI_MAX_BUFFER_INTS`, and flush that window to hardware with `buffer_icap_device_write()`. Read operations request chunks from hardware into BRAM and then copy words back out to the caller. The device-level helpers first reject busy or oversized operations, program the byte count and BRAM offset, set transfer direction through `RNC`, and poll until the hardware reports completion or the retry budget is exhausted. Reset is a simple status-register write used as an error-recovery step by the higher-level loops.

## Dependencies
- The shared `struct hwicap_drvdata` and constants from `xilinx_hwicap.h`.
- Big-endian MMIO accessors such as `in_be32()` and `out_be32()`.
- The higher-level frontend in `xilinx_hwicap.c`, which selects these functions through `buffer_icap_config`.

## Integration Points
This file is one of two backend implementations plugged into the common char driver. Its exported functions satisfy the `get_configuration`, `set_configuration`, `get_status`, and `reset` hooks expected by `xilinx_hwicap.c`.

## Risks
The BRAM window is small and the code assumes exact word accounting, so off-by-one mistakes or caller size mismatches can corrupt bitstreams or truncate readback. Busy polling with a fixed retry budget is simple but brittle under slow hardware. Error handling resets the device immediately, which may make recovery possible but can also discard context for debugging.

## Test/Build Signals
Build success requires the exported symbols to match declarations in `buffer_icap.h` and the common config table in `xilinx_hwicap.c`. Runtime signals include successful chunked transfers, absence of `-EBUSY`/`-EINVAL` on valid requests, and successful recovery after forced reset paths.
