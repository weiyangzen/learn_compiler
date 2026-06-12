# Research: sources/linux/drivers/video/fbdev/macmodes.h

## Purpose
This header defines the public contract for the MacOS video mode helper library. It gives framebuffer drivers stable numeric constants for Apple video modes, color modes, NVRAM offsets, and conversion/search helper prototypes.

## Important APIs and Data Structures
The header declares `VMODE_*` constants from `VMODE_NVRAM` through `VMODE_1600_1024_60`, plus `VMODE_MAX` and `VMODE_CHOOSE`. It declares `CMODE_NVRAM`, `CMODE_CHOOSE`, and concrete 8/16/32-bit color modes. Public functions are `mac_vmode_to_var()`, `mac_var_to_vmode()`, `mac_map_monitor_sense()`, and `mac_find_mode()`. `NV_VMODE` and `NV_CMODE` identify NVRAM locations for stored Mac display settings.

## Control Flow
The header has no runtime control flow. Its constants drive lookup paths in `macmodes.c` and conditional PowerMac mode selection in Matrox base code. Callers pass a `vmode`/`cmode` pair to receive an fbdev var, or pass an fbdev var to recover the closest Mac pair.

## Dependencies
Consumers need fbdev type definitions, especially `struct fb_var_screeninfo` and `struct fb_info`, before using the prototypes. The header is protected by `_VIDEO_MACMODES_H`.

## Integration Points
`macmodes.c` implements the declarations. `matroxfb_base.h` includes this header when `CONFIG_PPC_PMAC` is enabled, allowing Matrox startup parameters to accept Apple `vmode`/`cmode` values. Other Macintosh fbdev drivers can use the same constants to interoperate with NVRAM or monitor sense data.

## Risks
The numeric values are intended to match Apple values, so changing them would break firmware/NVRAM compatibility. `VMODE_MAX` must remain synchronized with the highest concrete mode. The header exposes `CMODE_16` as "actually 15" and `CMODE_32` as "actually 24", so callers must understand the historic Mac encoding rather than assuming exact packed pixel formats.

## Test and Build Signals
Build signals are clean compilation of `macmodes.c` and any drivers including this header. Validation should check that all public prototypes match their implementations and that `VMODE_MAX`, NVRAM offsets, and color-mode constants still agree with the conversion tables.
