# Research: sources/linux/arch/mips/cobalt/mtd.c

## Purpose
- Publishes the onboard firmware flash as a `physmap-flash` platform device with a single static partition.

## Important APIs and Data Structures
- `cobalt_mtd_partitions[]` defines one `"firmware"` partition spanning `0x80000` bytes.
- `cobalt_flash_data` passes bus width and partition metadata to the physmap driver.
- `cobalt_mtd_resource` maps the flash at `0x1fc00000-0x1fc7ffff`.

## Control Flow
- `cobalt_mtd_init()` registers a statically defined `platform_device` during `device_initcall`.

## Dependencies
- Depends on the physmap MTD driver and partition support in the MTD subsystem.

## Integration Points
- Exposes Cobalt boot flash to the generic MTD stack.

## Risks
- The partition table is fixed and minimal; mismatched flash geometry or layout changes would not be autodetected.

## Test/Build Signals
- Signals include successful `physmap-flash` probe and visibility of a single firmware partition.
