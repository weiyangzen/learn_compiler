# Research: sources/linux/arch/arm/mach-spear/spear300.c

## Purpose
This file registers the DT machine descriptor for SPEAr300 and supplies its DMA slave-channel map plus AMBA auxdata for SSP and DMA controller instantiation. It is the board-family glue between generic device-tree population and SPEAr300-specific DMA wiring.

## Important APIs/Data Structures
The most important data are `spear300_dma_info[]`, which lists PL08x channel names, signal numbers, mux values, and bus affinities, and `spear300_auxdata_lookup[]`, which associates DT devices with `pl022_plat_data` and `pl080_plat_data`. The key functions are `spear300_dt_init()` and `spear300_map_io()`.

## Control Flow
Machine init stores the DMA channel table into the shared `pl080_plat_data`, then calls `of_platform_default_populate()` with auxdata so generic DT device creation receives the required platform data. Map-IO delegates entirely to `spear3xx_map_io()`, and the machine descriptor wires in the shared timer and restart helpers.

## Dependencies
It depends on generic OF platform population, the shared `pl080_plat_data` and `pl022_plat_data` objects from elsewhere in the platform, and the PL08x DMA driver understanding the channel table schema. The descriptor also depends on family-common SPEAr3xx support outside this subset.

## Integration Points
This file is the SPEAr300-specific front end for the generic DMA mux allocator in `pl080.c`. Its channel table is the machine-level data that makes that allocator meaningful for actual peripherals.

## Risks
DMA channel descriptions are easy to get wrong and failures may appear only when a specific peripheral uses DMA. Since auxdata binds platform data to devices by compatible plus address, DT or address changes can silently disconnect the expected configuration.

## Test/Build Signals
Build signals include successful compilation of the channel table and auxdata. Runtime validation is successful OF device population and working DMA-backed SSP, UART, I2C, IRDA, ADC, JPEG, and RAS peripherals on SPEAr300 systems.
