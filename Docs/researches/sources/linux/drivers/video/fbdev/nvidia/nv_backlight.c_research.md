# Research: sources/linux/drivers/video/fbdev/nvidia/nv_backlight.c

## Purpose
`nv_backlight.c` adds raw backlight control for NVIDIA flat panels, mainly for systems where the panel backlight is driven through NVIDIA display registers. It registers a Linux backlight device when the main driver detects a flat panel and backlight support is enabled.

## Important APIs/Data Structures
The visible APIs are `nvidia_bl_init()` and `nvidia_bl_exit()`. `nvidia_bl_ops` contains `nvidia_bl_update_status()`, which writes brightness and power state to PCRTC, PMC, and PRAMDAC registers. Brightness conversion uses `MIN_LEVEL`, `MAX_LEVEL`, `LEVEL_STEP`, `FB_BACKLIGHT_LEVELS`, and the fbdev `info->bl_curve`.

## Control Flow
Initialization returns immediately for non-flat-panel outputs and, under `CONFIG_PMAC_BACKLIGHT`, only continues on matching PowerMac backlight hardware. It registers a `backlight_device`, installs a default curve, sets maximum brightness and power-on state, and immediately updates hardware. Updates compute the requested level with `backlight_get_brightness()`: nonzero brightness enables the backlight bit and restores panel sync control, while zero programs a blank/off control pattern. Exit unregisters `info->bl_dev`.

## Dependencies
The file depends on the backlight core, fbdev backlight helpers, PCI driver data, NVIDIA MMIO macros, and `struct nvidia_par`. Optional PowerMac filtering depends on `<asm/backlight.h>` and `machine_is(powermac)`.

## Integration Points
`nvidiafb_probe()` calls `nvidia_bl_init()` when the module/global `backlight` setting is enabled. `nvidiafb_remove()` calls `nvidia_bl_exit()`. The created device name is `nvidiabl%d` using the fb node number, making it visible through the kernel backlight class.

## Risks
The comments state that the allowed hardware brightness values are not fully known, so the driver uses conservative constants. `nvidia_bl_exit()` assumes `info->bl_dev` is valid; if init was skipped but exit is still called, safety depends on `backlight_device_unregister()` tolerating NULL in the kernel version. Register writes are flat-panel-specific and may not apply uniformly across chipsets.

## Test/Build Signals
Build requires `CONFIG_FB_NVIDIA_BACKLIGHT` and the backlight framework. Runtime success logs `nvidia: Backlight initialized`, while registration failure logs a warning. Tests should verify sysfs brightness changes, brightness zero/off behavior, restore on nonzero brightness, and no registration on CRT-only configurations.
