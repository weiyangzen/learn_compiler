# Research: sources/linux/arch/arm/mach-omap2/sr_device.c

## Purpose
Boot-time SmartReflex device glue for OMAP3/OMAP4/DRA7. It maps SmartReflex instances to voltage domains, reads per-voltage eFuse calibration data, and seeds `omap_sr_data` so the SmartReflex driver can do closed-loop voltage compensation.

## Important APIs/Data Structures
Notable callable symbols: `kzalloc_objs`, `omap_ctrl_readl`, `sr_init_by_name`, `strncmp`, `pr_err`, `voltdm_lookup`, `omap_voltage_get_volttable`, `sr_set_nvalues`.
Notable structs/types: `omap_volt_data`, `omap_sr_data`, `omap_sr_nvalue_table`, `omap_hwmod`, `omap_smartreflex_dev_attr`.

## Control Flow
Primary boot path is `omap_devinit_smartreflex()`: it chooses instance names for OMAP4/DRA7 or walks hwmods by SmartReflex class, then `sr_init_by_name()` resolves the matching voltage domain, pulls its voltage table, and `sr_set_nvalues()` reads eFuse-backed n-values into `omap_sr_pdata`. The file is data-seeding code only; it does not run SmartReflex control loops itself.

## Dependencies
Direct include dependencies: `linux/power/smartreflex.h`, `linux/err.h`, `linux/slab.h`, `linux/io.h`, `soc.h`, `omap_device.h`, `voltage.h`, `control.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports.

## Risks
Touches raw mmio registers directly, so wrong offsets or sequencing cause hard-to-debug boot/runtime failures.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`); contains explicit compile-time feature guards.
