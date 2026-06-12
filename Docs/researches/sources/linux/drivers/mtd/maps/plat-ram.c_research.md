# Research: sources/linux/drivers/mtd/maps/plat-ram.c

## Purpose
`plat-ram.c` implements a platform-device MTD map driver for RAM regions described as `mtd-ram`.

## Important APIs/Data Structures
`struct platram_info` stores device, MTD, `map_info`, and `struct platdata_mtd_ram`. `platram_setrw()` calls an optional platform callback to switch the region between read-only and read-write. The driver registers under platform name `mtd-ram`.

## Control Flow
Probe requires platform data, allocates state, maps the first memory resource, fills `map_info` from resource and platform data, calls `simple_map_init()`, probes configured map probes or falls back to `map_ram`, sets the MTD parent, switches the region read-write, and registers partitions or the whole device. Remove unregisters/destroys the MTD, switches RAM read-only, and frees state.

## Dependencies
The driver depends on platform resources, MTD map and partition APIs, `map_ram`, and optional platform data callbacks for read/write control.

## Integration Points
It is a child target for board code and PISMO-created SRAM devices. MTD partition parsers and static partitions come from `platdata_mtd_ram`.

## Risks
The logic registers the whole device again when `pdata->nr_partitions` is nonzero after `mtd_device_parse_register()`, which may be unintended depending on MTD semantics. Missing or wrong platform data prevents probing. The region is made writable before registration completes.

## Test/Build Signals
Build is controlled by `CONFIG_MTD_PLATRAM`. Runtime logs include missing platform data, mapping/probe failures, partition registration failure, and successful MTD registration.
