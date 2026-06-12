# Research: sources/linux/arch/m68k/coldfire/firebee.c

## Purpose
This file adds FireBee board-specific NOR flash registration on top of generic ColdFire support. It describes the flash window, partitions it into boot, FPGA, and image regions, and registers a `physmap-flash` platform device.

## Important APIs/Data Structures
- `firebee_flash_parts[]`: partition table for `dBUG`, `FPGA`, and `image`.
- `firebee_flash_data`: `struct physmap_flash_data` defining bus width and partitions.
- `firebee_flash_resource`: physical flash range at `0xe0000000`.
- `firebee_flash`: `struct platform_device` named `"physmap-flash"`.
- `init_firebee()`: `arch_initcall()` entry that registers the device.

## Control Flow
There is no dynamic runtime logic beyond initialization. During early boot `init_firebee()` registers the single flash platform device, making the MTD subsystem probe the region and expose the predefined partitions.

## Dependencies
The file depends on Linux platform-device and MTD physmap support plus ColdFire base headers for board compilation context. All actual flash access is delegated to generic MTD drivers.

## Integration Points
This board file complements the generic ColdFire device layer by registering storage that is external to the core SoC. Its only downstream consumer is the `physmap-flash` driver stack and the MTD partition layer.

## Risks
The partition layout is hard-coded, so any board variant with different flash sizing or bootloader placement would be misdescribed. The file also assumes a 16-bit flash bus width.

## Test/Build Signals
- Built when `CONFIG_FIREBEE` selects it and activated by `arch_initcall(init_firebee)`.
- Runtime validation is straightforward: boot logs should show the flash device and its three partitions.
- There are no dedicated tests; correctness is visible through MTD enumeration and read/write behavior.
