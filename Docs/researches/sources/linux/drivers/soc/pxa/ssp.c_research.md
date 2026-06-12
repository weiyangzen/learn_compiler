# Research: sources/linux/drivers/soc/pxa/ssp.c

## Purpose
This driver is the generic PXA SSP port registry. It discovers SSP platform devices, maps their resources, and exports request/free helpers for client drivers that need exclusive access to a port.

## Important APIs/Data Structures
The global `ssp_list` tracks probed `struct ssp_device` entries protected by `ssp_lock`. Exported APIs are `pxa_ssp_request()`, `pxa_ssp_request_of()`, and `pxa_ssp_free()`. OF and platform ID tables map compatibles or device names to SSP hardware types such as `PXA25x_SSP`, `PXA27x_SSP`, `PXA3xx_SSP`, `PXA168_SSP`, and `PXA910_SSP`.

## Control Flow
Probe allocates an `ssp_device`, gets the clock, requests and maps the MMIO resource, obtains the IRQ, determines the hardware type from OF or platform ID data, initializes usage state, adds the device to `ssp_list`, and stores drvdata. Clients request by numeric port or OF node; if an unused matching entry exists, its use count and label are set. Remove deletes the entry from the global list.

## Dependencies
The driver depends on platform resources, clocks, IRQ resources, OF matching, MMIO mapping, mutexes, and `linux/pxa2xx_ssp.h`. It registers at `arch_initcall()` time so legacy board support can find ports early.

## Integration Points
Client drivers use the exported request/free helpers to reserve a probed SSP port and then access fields in `struct ssp_device` for MMIO, IRQ, clock, and physical base. Device tree clients can bind by node through `pxa_ssp_request_of()`.

## Risks
The request helpers initialize `ssp` to `NULL` but later compare `&ssp->node` after the loop; this relies on list iteration setting `ssp` and is fragile for an empty list. Use counts are manually managed and removal does not check active users. OF compatible strings include both `mrvl` and `mvrl` spellings, so bindings and clients must match the table exactly.

## Test/Build Signals
Build with `CONFIG_PXA_SSP=y/m`. Runtime checks should verify clock acquisition, MMIO/IRQ resources, request/free exclusivity, OF-node matching, platform-ID matching, and behavior when clients request nonexistent or already-used ports.
