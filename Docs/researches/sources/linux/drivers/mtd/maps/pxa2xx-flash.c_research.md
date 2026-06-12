# Research: sources/linux/drivers/mtd/maps/pxa2xx-flash.c

## Purpose
`pxa2xx-flash.c` maps NOR flash on Intel XScale PXA2xx platforms using platform data and provides cache-invalidation support for cached flash mappings.

## Important APIs/Data Structures
`struct pxa2xx_flash_info` stores the probed `mtd_info` and `map_info`. Platform data `struct flash_platform_data` supplies map name, flash width, partitions, and partition count. `pxa2xx_map_inval_cache()` invalidates ARM D-cache lines for a mapped range.

## Control Flow
Probe gets the memory resource and platform data, allocates state, fills `map_info`, ioremaps normal and cached aliases, assigns the invalidation callback, initializes simple map operations, probes the platform-specified map driver, sets MTD parent, and registers parsed/static partitions. Remove unregisters/destroys the MTD, unmaps both aliases, and frees state. Shutdown suspends then resumes the MTD to leave the flash in a sane state.

## Dependencies
The file depends on PXA platform data, ARM cache maintenance instructions, MTD map/chip/partition APIs, and platform resources.

## Integration Points
The driver binds as `pxa2xx-flash` and exposes platform-described flash to the MTD core. Partition parsers include RedBoot and command-line parsers.

## Risks
Probe assumes valid platform data. Cached mapping failure is only warned and allowed. Cache invalidation is architecture-specific inline assembly and must match PXA cacheline behavior.

## Test/Build Signals
Build is gated by `CONFIG_MTD_PXA2XX`. Runtime logs include probe address/bankwidth, cached mapping warnings, normal `ioremap` failure, and chip-probe failure.
