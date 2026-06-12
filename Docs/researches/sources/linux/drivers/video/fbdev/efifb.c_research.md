# Research: sources/linux/drivers/video/fbdev/efifb.c

## Purpose
This file implements the generic EFI/UEFI framebuffer driver. It registers a simple truecolor fbdev instance from firmware-provided `screen_info`, maps the linear framebuffer with EFI-compatible memory attributes, and optionally restores BGRT boot graphics for deferred console takeover.

## Important APIs/Data Structures
`struct efifb_par` stores the pseudo palette and framebuffer resource range. `efifb_defined` and `efifb_fix` hold the default var/fix templates. Important callbacks are `efifb_setcolreg()` and `efifb_destroy()`. Optional BGRT support uses packed BMP header structures and `efifb_show_boot_graphics()`.

## Control Flow
The built-in platform driver probes `efi-framebuffer` devices carrying `struct sysfb_display_info`. Probe copies `screen_info`, parses `video=efifb` options, validates EFI video type, line length, depth, pages, and base address, computes remap size, reserves memory if possible, allocates fb_info, checks EFI memory-map attributes, maps the framebuffer, restores BGRT graphics if configured and valid, fills var/fix fields, applies panel-orientation quirks, allocates a colormap, acquires the aperture, and registers the framebuffer with devm cleanup.

## Dependencies
The file depends on EFI and sysfb data, aperture management, fbdev, platform devices, EFI memory descriptors, optional ACPI BGRT, optional framebuffer console deferred takeover, and DRM panel-orientation quirk helpers.

## Integration Points
Firmware/sysfb creates the platform device consumed here. The driver provides early/simple graphics until a native DRM or fbdev driver claims the aperture. Sysfs exposes base, line length, width, height, and depth attributes from the copied screen info.

## Risks
Global state such as `request_mem_succeeded` and `mem_flags` is shared, which is acceptable for the intended singleton firmware framebuffer but would be risky for multiple devices. The failure path releases `size_total` while the successful reservation used `size_remap`, so resource-size reasoning is delicate. BGRT restoration parses firmware-provided BMP data and must reject invalid dimensions, rotation, or offsets to avoid writing outside the mapped screen.

## Test/Build Signals
Build signals require EFI framebuffer/sysfb support and the DRM helper headers used for orientation quirks. Runtime signals include efifb probe logs with framebuffer address and mode, correct sysfs attributes, successful aperture acquisition, and proper fallback or handoff when a native graphics driver loads.
