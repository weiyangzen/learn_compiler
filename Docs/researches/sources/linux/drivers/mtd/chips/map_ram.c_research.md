# Research: sources/linux/drivers/mtd/chips/map_ram.c

## Purpose
This file implements a simple map-backed RAM MTD chip driver named `"map_ram"`. It exposes a memory-mapped RAM window through MTD read, write, erase, panic-write, and optional direct-point operations.

## Important APIs and Data Structures
- Registered driver: `mapram_chipdrv`.
- Probe: `map_ram_probe`.
- MTD callbacks: `mapram_read`, `mapram_write`, `mapram_erase`, `mapram_point`, `mapram_unpoint`, and `mapram_nop`.

## Control Flow
`map_ram_probe` allocates an `mtd_info`, marks `map->fldrv`, sets type `MTD_RAM`, size from `map->size`, capabilities `MTD_CAP_RAM`, one-byte writesize, read/write/erase callbacks, and panic write support. If `map->phys != NO_XIP`, direct mapping callbacks return virtual and optional physical addresses. Erase writes all-ones words across the requested range using `map_word_ff` and `map_write`.

## Dependencies
The driver depends on the MTD map abstraction for copying and word writes. It uses `map->virt` and `map->phys` for direct-point support and the chip registry for module registration.

## Integration Points
Map providers can call `do_map_probe("map_ram", map)` for RAM-backed MTD regions. The MTD core sees it as RAM and can layer block or filesystem users over it. `map_destroy` frees the allocated `mtd_info`.

## Risks
The disabled probe-time RAM verification means the driver trusts the caller's map. Erase loops by bank width and assumes range alignment sufficient for map writes. Direct-point returns raw mapped addresses and requires a valid `map->virt`.

## Test and Build Signals
Build signal is registration of `"map_ram"`. Runtime tests should cover read/write round-trips, erase setting bytes to `0xff`, panic-write availability, direct-point behavior with and without `NO_XIP`, and map destruction.
