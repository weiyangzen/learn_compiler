# Research: sources/linux/drivers/mtd/maps/netsc520.c

## Purpose
`netsc520.c` maps the flash bank on the AMD NetSc520 demonstration board and registers a fixed partition layout.

## Important APIs/Data Structures
`netsc520_map` describes a 1 MiB, 32-bit window at physical `0x00200000`. `partition_info` defines boot kernel, low BIOS, filesystem, and high BIOS partitions. `mymtd` stores the detected MTD.

## Control Flow
Init maps the window, initializes simple map callbacks, probes in order with `cfi_probe`, `map_ram`, then `map_rom`, and registers the fixed partitions if a map driver succeeds. Cleanup unregisters, destroys, and unmaps.

## Dependencies
The driver depends on AMD Elan/NetSc520 platform assumptions, MTD CFI/RAM/ROM map probes, partition registration, and MMIO mapping.

## Integration Points
It exposes one physical flash bank as a partitioned MTD device. The partition comments warn that only the filesystem partition is intended for mounting.

## Risks
The file comments describe a 16 MiB bank, but the map constants show a 1 MiB window, so the source should be checked against board reality. Fixed BIOS partitions are dangerous to mount or write. Incorrect map size would truncate or misrepresent flash.

## Test/Build Signals
Build is gated by `CONFIG_MTD_NETSC520`. Runtime logs show device size/address, `ioremap` failure, and missing probe support.
