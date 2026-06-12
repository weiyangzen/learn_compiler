# Research: sources/linux/drivers/mtd/chips/map_rom.c

## Purpose
This file implements a simple map-backed ROM MTD chip driver named `"map_rom"`. It exposes a memory-mapped read-only region as an MTD ROM device.

## Important APIs and Data Structures
- Registered driver: `maprom_chipdrv`.
- Probe: `map_rom_probe`.
- Device-tree helper: `default_erasesize`.
- MTD callbacks: `maprom_read`, `maprom_write`, `maprom_erase`, `maprom_point`, `maprom_unpoint`, and `maprom_nop`.

## Control Flow
`map_rom_probe` allocates `mtd_info`, stores the map, sets type `MTD_ROM`, size from the map, capability `MTD_CAP_ROM`, read/direct-point callbacks, and write/erase callbacks that reject modification with `-EROFS`. `default_erasesize` uses a device-tree `erase-size` property when present, otherwise falls back to the full map size.

## Dependencies
The file depends on the MTD map abstraction, Open Firmware property reads, and chip-driver registration infrastructure.

## Integration Points
Map drivers can use `do_map_probe("map_rom", map)` for firmware or ROM windows. Consumers can read or direct-map contents, while write and erase paths fail as read-only. Device tree can influence the nominal erase size exposed to MTD users.

## Risks
The driver does not validate that the mapped region is truly read-only. `maprom_point` requires `map->virt`; callers must handle `-EINVAL` otherwise. Device-tree `erase-size` is trusted as a big-endian 32-bit value.

## Test and Build Signals
Build signal is registration of `"map_rom"`. Runtime tests should verify reads match the backing map, writes and erases return `-EROFS`, direct-point returns expected addresses, and `erase-size` property handling works.
