# Research: sources/linux/arch/arm/mach-spear/spear310.c

## Purpose
This file registers the DT machine descriptor for SPEAr310 and provides its richer DMA and UART auxdata configuration. It extends the SPEAr300 pattern by binding DMA-backed PL011 platform data for five additional UARTs.

## Important APIs/Data Structures
Key data are `spear310_dma_info[]`, `spear310_uart_data[]`, and `spear310_auxdata_lookup[]`. The first describes PL08x channel routing, the second supplies DMA filter parameters for each PL011 UART, and the third binds SSP, DMA, and UART platform data to DT devices by base address. `spear310_dt_init()` installs the DMA channel table and populates devices.

## Control Flow
During machine init, the code updates `pl080_plat_data` with the SPEAr310 DMA map and then calls `of_platform_default_populate()` with auxdata so each PL011 device receives the correct DMA wiring metadata. Map-IO delegates to `spear3xx_map_io()`, and the machine descriptor binds shared timer and restart helpers.

## Dependencies
It depends on generic OF platform population, PL08x and PL011 platform-data conventions, shared `pl080_plat_data` and `pl022_plat_data`, and the family-common SPEAr3xx infrastructure. The fixed UART base addresses must match the DT nodes for auxdata to apply.

## Integration Points
This file integrates directly with `pl080.c` through its DMA signal table and with the generic AMBA serial driver through `amba_pl011_data`. It is the SPEAr310-specific device-instantiation layer on top of shared 3xx platform support.

## Risks
The volume of per-peripheral channel metadata increases the chance of copy/paste or address mismatch errors. As with SPEAr300, auxdata mismatches can silently leave devices without the intended DMA configuration.

## Test/Build Signals
Build signals are successful compilation of the auxdata and channel tables. Runtime validation includes correct device population and DMA-backed operation of SSP, the DMA controller, and all extra PL011 UARTs on SPEAr310 boards.
