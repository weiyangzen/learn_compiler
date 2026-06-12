# Research: sources/linux/drivers/mtd/maps/sun_uflash.c

## Purpose
This file is the Sun user-programmable flash platform driver. It deliberately handles only Open Firmware `flashprom` nodes marked with the `user` property and avoids OBP firmware flash for safety.

## Important APIs/Data Structures
`struct uflash_dev` owns a device name, copied `map_info`, and probed `mtd_info`. `uflash_map_templ` provides default size and 8-bit bus width. OF resource data supplies physical address, size, and model string.

## Control Flow
`uflash_probe()` rejects nodes without the `user` property and then calls `uflash_devinit()`. Initialization rejects unsupported non-CFI resource layouts, allocates state, copies/tweaks the map template, maps the resource with `of_ioremap()`, runs `simple_map_init()`, probes with `cfi_probe`, registers the MTD device, and stores driver data. `uflash_remove()` unregisters and destroys the MTD device, unmaps the OF resource, and frees state.

## Dependencies
The driver depends on OF platform-device binding, OF resources/properties, MTD simple map and CFI probing, and SPARC/Sun PROM support headers.

## Integration Points
The `of_device_id` table matches nodes named `flashprom`, while `uflash_probe()` further filters for `user`. Registered MTD devices are whole devices without partitions in this file.

## Risks
Resource index assumptions are strict: `op->resource[1].flags` is used to detect unsupported non-CFI devices. The driver trusts OF model strings for map names. There is no partition parser hook, so layout discovery must happen elsewhere if needed.

## Test/Build Signals
Build requires OF platform and MTD map support. Runtime success is an OF-matched user flash node, successful CFI probe, and an MTD device named from the model property or default template.
