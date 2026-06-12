# Research: sources/linux/include/linux/mtd/physmap.h

## Purpose
Defines platform data for physically mapped flash devices handled by the physmap MTD driver.

## Important APIs/data structures
`struct physmap_flash_data` stores bus width, optional probe type, partition table/count, per-device width, and a `set_vpp()` callback that receives the platform device and desired VPP state.

Local declaration scan: 1 macros, 4 struct declarations, 0 enum declarations. Notable declarations include structs `map_info`, `platform_device`, `physmap_flash_data`, `mtd_partition`.

## Control flow
Platform code supplies this structure; the physmap driver maps resources, fills `struct map_info`, toggles VPP through the callback when needed, probes the requested flash type, and registers MTD partitions.

## Dependencies
Includes `linux/types.h`; forward declares `struct map_info` and `struct platform_device` and uses `struct mtd_partition` from caller context. Direct include scan: `<linux/mtd/mtd.h>`, `<linux/mtd/partitions.h>`.

## Integration points
Bridges board files/platform devices to map-based NOR or ROM chip drivers and MTD partition registration.

## Risks
Bus width and device width must match hardware wiring. An incorrect probe type can skip the right chip driver. VPP sequencing is board-specific and can prevent programming if wrong.

## Test/build signals
Build signals are physmap and map chip drivers. Runtime signals include successful resource mapping, chip probe, VPP transitions during writes, and expected partition layout.
