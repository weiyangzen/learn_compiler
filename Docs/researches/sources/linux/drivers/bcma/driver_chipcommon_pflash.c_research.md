# Research: sources/linux/drivers/bcma/driver_chipcommon_pflash.c

## Purpose

This file prepares support for ChipCommon-attached parallel flash by filling a `physmap-flash` platform-device template with width and memory-resource information derived from BCMA hardware.

## Important APIs/Data Structures

- `bcma_pflash_data` is a `struct physmap_flash_data` carrying partition probe types and flash bus width.
- `bcma_pflash_resource` is the memory resource template for the flash window.
- Global `struct platform_device bcma_pflash_dev` is the deferred platform-device template.
- `bcma_pflash_init()` is the initializer.

## Control Flow

- `bcma_pflash_init()` marks `cc->pflash.present = true`.
- It reads `BCMA_CC_FLASH_CFG` to determine whether the flash bus width is 8-bit or 16-bit and stores that in `bcma_pflash_data.width`.
- It then assigns the resource start/end addresses using the SoC flash window constants.
- Like the NAND path, it prepares metadata only; actual platform-device registration is expected later.

## Dependencies

- Depends on BCMA ChipCommon registers/constants and MTD `physmap` platform-data definitions.
- Uses the `bcm47xxpart` partition parser list.

## Integration Points

- Called from flash detection in `driver_chipcommon.c`.
- Bridges BCMA-discovered flash hardware into the generic `physmap-flash` driver model.

## Risks

- Uses global mutable templates, so it assumes one effective prepared parallel-flash instance at a time.
- The width detection logic is simple and tied to one hardware config bit; wrong interpretation would misconfigure the MTD layer.

## Test/Build Signals

- Build inclusion depends on `CONFIG_BCMA_PFLASH`.
- Runtime success is indicated by correct `present` state and platform-data/resource preparation for later registration.
