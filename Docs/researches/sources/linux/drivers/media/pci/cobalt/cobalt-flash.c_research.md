# Research: sources/linux/drivers/media/pci/cobalt/cobalt-flash.c

## Purpose
Exposes the Cobalt board NOR flash as an MTD device using a custom `map_info` backed by the Cobalt CPU bus aperture.

## Important APIs/Data Structures
The public functions are `cobalt_flash_probe` and `cobalt_flash_remove`. `cobalt_flash_map` describes a 64 MB, 16-bit-bankwidth CFI flash. Custom map callbacks are `flash_read16`, `flash_write16`, `flash_copy_from`, and `flash_copy_to`.

## Control Flow
Probe sets `map->virt` to BAR1, installs callback functions, calls `do_map_probe("cfi_probe", map)`, stores the returned `mtd_info` in `cobalt->mtd`, sets owner/parent, and registers the MTD device. Remove unregisters and destroys the map if present.

## Dependencies
Depends on Linux MTD map/CFI APIs and Cobalt CPU bus helpers from `cobalt-driver.h`. Flash offsets are translated through `COBALT_BUS_FLASH_BASE`.

## Integration Points
`cobalt-driver.c` calls probe after successful card initialization and remove during PCI removal. The MTD device provides userspace/kernel access to onboard flash contents.

## Risks
`cobalt_flash_map` is a static global, so multiple Cobalt cards would share one map object and could race or overwrite `virt`. `flash_copy_to` logs each write and assembles 16-bit writes from bytes; odd alignment behavior needs hardware validation.

## Test/Build Signals
Build requires MTD complex mapping support from Kconfig. Runtime signals are successful CFI probe, MTD device registration, readable flash contents, write/erase behavior if supported, and clean removal without stale `cobalt->mtd`.
