# Research: sources/linux/drivers/mtd/maps/sa1100-flash.c

## Purpose
This file is the SA11x0 platform map driver for CFI-compatible flash. It discovers one or more platform memory resources, maps them into `map_info` instances, probes each bank through the MTD map layer, optionally concatenates multiple banks, and registers the resulting MTD device with parsed or platform-supplied partitions.

## Important APIs/Data Structures
`struct sa_subdev_info` wraps the per-bank name, `map_info`, probed `mtd_info`, and `flash_platform_data`. `struct sa_info` owns the aggregate MTD pointer and flexible array of subdevices. The driver uses `flash_platform_data` hooks for board-specific `init`, `exit`, `set_vpp`, partition fallback data, and probe name. `sa1100_set_vpp()` serializes VPP enable/disable through `sa1100_vpp_lock` and `sa1100_vpp_refcnt`.

## Control Flow
`sa1100_mtd_probe()` obtains platform data, calls `sa1100_setup_mtd()`, and registers partitions with `mtd_device_parse_register()`. Setup counts `IORESOURCE_MEM` resources, calls the optional board init hook, maps and probes each subdevice with `sa1100_probe_subdev()`, and either exposes the single bank directly or builds a concatenated device with `mtd_concat_create()`. Removal calls `sa1100_destroy()`, which unregisters, destroys concat state when used, destroys each subdevice, frees `sa_info`, and runs the platform exit hook.

## Dependencies
The code depends on SA1100 chip-select constants and MSC register bits from machine headers, generic MTD map/probe APIs, platform devices/resources, `ioremap()`, `request_mem_region()`, and optional MTD concat support.

## Integration Points
The platform driver name is `sa1100-mtd`. Partition parsing tries `cmdlinepart` then `RedBoot`, falling back to `plat->parts`. Each final MTD device is parented to the platform device for device-model visibility.

## Risks
Bank width inference only explicitly handles CS0 and CS1; unknown bases are treated as CS0. VPP is a global reference count shared across banks, so incorrect nesting or failed callers can leave VPP in the wrong state. Partial probe failures are tolerated only for `-ENXIO` after at least one bank has been found.

## Test/Build Signals
Build coverage needs the SA1100 architecture headers and MTD map/concat APIs. Runtime signals are probe logs reporting CFI device address, size, and bus width, plus successful creation of `/proc/mtd` entries and parsed partitions.
