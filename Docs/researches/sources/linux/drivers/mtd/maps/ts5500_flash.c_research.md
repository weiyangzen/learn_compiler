# Research: sources/linux/drivers/mtd/maps/ts5500_flash.c

## Purpose
This file maps the fixed flash window on the Technology Systems TS-5500 board. It exposes the board flash as three static partitions corresponding to Drive A, BIOS, and Drive B.

## Important APIs/Data Structures
`ts5500_map` describes a 2 MiB, 8-bit flash window at physical address `0x09400000`. `ts5500_partitions[]` defines partition offsets and lengths. `mymtd` holds the probed MTD device.

## Control Flow
`init_ts5500_map()` ioremaps the fixed window, initializes the simple map, probes first with `jedec_probe` and then `map_rom`, assigns module ownership, and registers the static partition table. `cleanup_ts5500_map()` unregisters and destroys the MTD device when present, then unmaps the window.

## Dependencies
The code depends on generic `ioremap()`, MTD map probing, JEDEC/map_rom probe drivers, and partition registration.

## Integration Points
It is a legacy module init/exit driver with no platform data or device tree binding. The fixed partitions integrate with MTD users and flash translation layers such as RFD, as described by the file comments.

## Risks
Detection depends on board jumper state. The fixed physical address and static partition layout assume the TS-5500 board configuration and can expose the wrong regions on incompatible hardware. The code does not request the memory region before mapping.

## Test/Build Signals
Build requires MTD map and partition support. Runtime success is a JEDEC or map_rom probe and three MTD partitions with the expected names.
