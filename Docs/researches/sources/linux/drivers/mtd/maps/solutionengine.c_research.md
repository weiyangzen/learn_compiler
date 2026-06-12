# Research: sources/linux/drivers/mtd/maps/solutionengine.c

## Purpose
This file supports flash and EPROM on Hitachi Solution Engine and similar SH boards. It detects whether flash is at address 0 or 0x01000000, adjusts EPROM mapping to the opposite location, and registers both devices when present.

## Important APIs/Data Structures
`soleng_flash_map` and `soleng_eprom_map` are `struct map_info` descriptors with fixed 4 MiB size and 32-bit bank width. `flash_mtd` and `eprom_mtd` hold probe results. The partition parser list contains `RedBoot` and `cmdlinepart`.

## Control Flow
`init_soleng_maps()` sets initial physical and SH segment virtual addresses, initializes both maps, and probes flash at offset 0 with `cfi_probe`. If that fails, it swaps flash and EPROM addresses and probes flash again at 0x01000000. It then probes EPROM as `map_rom`, registers it if present, and parses/registers flash partitions. `cleanup_soleng_maps()` unregisters and destroys EPROM first, then flash.

## Dependencies
The code depends on SH address translation macros `P1SEGADDR` and `P2SEGADDR`, MTD map probes, and MTD partition parsing.

## Integration Points
It is a legacy module init/exit map driver. Flash partitioning is delegated to RedBoot or command-line parsers; EPROM is registered as a whole read-only device.

## Risks
The driver assumes only two possible flash/EPROM placements and does not ioremap or reserve resources in the generic resource tree. Failure to detect flash aborts the module entirely, while EPROM absence is tolerated.

## Test/Build Signals
Build requires SH architecture mapping macros and MTD map/partition support. Runtime success is visible through probe printk messages, the final flash/EPROM address log, and registered MTD devices.
