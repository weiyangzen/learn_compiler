# Research: sources/linux/arch/arm/mach-omap2/usb-tusb6010.c

## Purpose
Board helper for bringing up a TUSB6010 USB controller behind the OMAP GPMC. It allocates async/sync chip-select windows, computes timing registers for both access modes, retimes them when the USB clocking mode changes, and finally registers the platform device.

## Important APIs/Data Structures
Notable callable symbols: `tusb_set_async_mode`, `memset`, `gpmc_calc_timings`, `gpmc_cs_set_timings`, `tusb_set_sync_mode`, `tusb6010_platform_retime`, `printk`, `gpmc_cs_request`.
Notable structs/types: `gpmc_settings`, `gpmc_device_timings`, `gpmc_timings`, `resource`, `platform_device`, `musb_hdrc_platform_data`.

## Control Flow
Board code calls `tusb6010_setup_interface()`. That function requests asynchronous and synchronous GPMC chip-select regions, applies baseline bus settings, computes timings with `tusb_set_async_mode()`/`tusb_set_sync_mode()`, saves the reference clock period, and registers the `musb-tusb` platform device. If the TUSB clocking mode changes later, the driver can call back into `tusb6010_platform_retime()` to reprogram GPMC timings.

## Dependencies
Direct include dependencies: `linux/err.h`, `linux/string.h`, `linux/types.h`, `linux/errno.h`, `linux/delay.h`, `linux/platform_device.h`, `linux/export.h`, `linux/platform_data/usb-omap.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `platform_device_register`.

## Risks
No special algorithmic risk stands out, but this machine-layer code still has high blast radius because it runs during boot and hardware bring-up.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`).
