# Research: sources/linux/drivers/mtd/maps/tsunami_flash.c

## Purpose
This file exposes flash on Alpha Tsunami TIG bus systems as an MTD map. It uses TIG-specific byte accessors instead of a normal memory-mapped window and limits all operations to 8-bit access.

## Important APIs/Data Structures
`tsunami_flash_map` is a custom `map_info` with `read`, `write`, `copy_from`, and `copy_to` callbacks backed by `tsunami_tig_readb()` and `tsunami_tig_writeb()`. `MAX_TIG_FLASH_SIZE` bounds the exposed range, and `tsunami_flash_mtd` stores the probe result.

## Control Flow
`init_tsunami_flash()` enables flash access by writing `FLASH_ENABLE_BYTE` to `FLASH_ENABLE_PORT`, then probes using `cfi_probe`, `jedec_probe`, and `map_rom` in order. On success it sets owner and registers a whole MTD device. `cleanup_tsunami_flash()` unregisters and destroys the device if it was created.

## Dependencies
The driver depends on Alpha Tsunami core TIG accessors, MTD map probing, and generic MTD registration.

## Integration Points
It is a legacy module init/exit driver. It does not define partitions and does not use platform or PCI discovery; the map is compiled for the target board class.

## Risks
The code enables flash but does not disable it on exit despite defining disable constants. Copy helpers silently stop at `MAX_TIG_FLASH_SIZE`, so callers requesting beyond the end may receive partial effects through the map layer. The driver intentionally avoids wider operations, so any probe requiring wider bus semantics would fail.

## Test/Build Signals
Build requires Alpha Tsunami headers and MTD map support. Runtime success is the creation of one MTD device after one of the probe types succeeds.
