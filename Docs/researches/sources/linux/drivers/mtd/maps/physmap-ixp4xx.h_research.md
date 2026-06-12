# Research: sources/linux/drivers/mtd/maps/physmap-ixp4xx.h

## Purpose
This header declares the IXP4xx physmap OF helper and supplies a no-op inline fallback when IXP4xx support is disabled.

## Important APIs/Data Structures
The API is `of_flash_probe_ixp4xx(struct platform_device *pdev, struct device_node *np, struct map_info *map)`, which may customize `map_info` operations for IXP4xx flash.

## Control Flow
When `CONFIG_MTD_PHYSMAP_IXP4XX` is set, the real helper from `physmap-ixp4xx.c` is linked. Otherwise the inline helper returns `0`, so generic physmap code proceeds with default map operations.

## Dependencies
The header includes OF, platform-device, and MTD map declarations. The implementation requires architecture-specific behavior controlled by Kconfig.

## Integration Points
`physmap-core.c` includes this header and calls the helper for every OF map. The fallback design keeps the core driver independent from optional platform support.

## Risks
Using the fallback on IXP4xx hardware would omit required endian/address workarounds. Prototype drift would surface as compile errors in the physmap composite object.

## Test/Build Signals
Build coverage should include `CONFIG_MTD_PHYSMAP_IXP4XX=y` and disabled configurations. Runtime fallback has no log output.
