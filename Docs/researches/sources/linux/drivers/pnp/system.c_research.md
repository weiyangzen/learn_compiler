# Research: sources/linux/drivers/pnp/system.c

## Purpose
Registers a PnP driver that reserves motherboard/system resources described by firmware device IDs such as `PNP0c02` and `PNP0c01`, preventing later dynamic allocation from colliding with fixed platform ranges.

## Important APIs/Data Structures
The local match table `pnp_dev_table` targets general system and memory-controller resources. Helpers are `reserve_range`, `reserve_resources_of_dev`, `system_pnp_probe`, and `pnp_system_init`; the `system_pnp_driver` uses `PNP_DRIVER_RES_DO_NOT_CHANGE` so resource assignment is not modified.

## Control Flow
At `fs_initcall`, the driver registers with the PnP core. Probe walks each matched device's I/O and memory resources, skips disabled, zero, sub-0x100 I/O, and invalid I/O ranges, then reserves valid regions with `request_region` or `request_mem_region`. Successful reservations clear `IORESOURCE_BUSY` and retain a small allocated region name.

## Dependencies
The file depends on the PnP driver model, generic resource reservation APIs, initcall ordering, and current resources previously discovered by PnP protocol backends.

## Integration Points
It integrates between PCI BAR claiming and PCI assignment for uninitialized devices, as documented by the initcall comment. It consumes `pnp_get_resource` from `resource.c` and publishes reservations in the global I/O and memory resource trees.

## Risks
Reservation failures are logged as usually harmless because other quirks may have reserved the same range. Region name memory is intentionally kept for successful reservations. Skipping low I/O ports relies on architecture-level reservations already covering standard PC hardware.

## Test/Build Signals
Build coverage requires PnP system-driver support in the PnP core. Runtime signals are boot logs for `PNP0c02` and `PNP0c01` resources, absence of PCI allocation overlaps with reserved motherboard regions, and correct behavior when duplicate reservations already exist.
