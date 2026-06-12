# Research: sources/linux/drivers/soc/bcm/brcmstb/common.c

## Purpose
Provides common Broadcom STB SoC identification support. It reads family and product IDs from the SUN_TOP_CTRL block early, exports those values, and registers a Linux `soc_device`.

## Important APIs/Data Structures
Global `family_id` and `product_id` are exposed through `brcmstb_get_family_id()` and `brcmstb_get_product_id()`. `sun_top_ctrl_match` lists accepted device-tree compatibles. `soc_device_attribute` carries formatted family, SoC ID, and revision strings.

## Control Flow
`brcmstb_soc_device_early_init()` runs as an `early_initcall`, finds the SUN_TOP_CTRL node, maps it, reads offsets 0 and 4, and unmaps. `brcmstb_soc_device_init()` later allocates attributes, formats the ID/revision fields, and calls `soc_device_register()`.

## Dependencies
Uses OF matching and address mapping, sysfs SoC bus support, and Linux allocation helpers. Other Broadcom STB files depend on its exported ID accessors.

## Integration Points
`biuctrl.c` consumes `brcmstb_get_family_id()` to select BIU tuning and errata paths. The registered `soc_device` exposes identity through the standard SoC bus.

## Risks
If early mapping fails, IDs remain zero and later consumers may skip platform-specific tuning. Allocation failure in the arch init path prevents SoC device registration. Revision formatting assumes Broadcom product ID bit layout.

## Test/Build Signals
Boot on a compatible STB device should populate SoC bus attributes and allow callers to read nonzero family/product IDs. Multi-platform kernels without a matching node should silently skip this support.
