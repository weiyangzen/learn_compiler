# Research: sources/linux/drivers/video/fbdev/sis/sis_accel.c

## Purpose
This source implements the SiS fbdev 2D acceleration entry points used by fbcon. It provides accelerated rectangle fill, screen-to-screen copy, and synchronization for SiS 300 and 315/330/340-style engines, falling back to generic cfb helpers when acceleration is disabled or the engine is unavailable.

## Important APIs and Data Structures
The exported functions are `sisfb_initaccel()`, `sisfb_syncaccel()`, `fbcon_sis_sync()`, `fbcon_sis_fillrect()`, and `fbcon_sis_copyarea()`. Internal engine routines are split by chip family under `CONFIG_FB_SIS_300` and `CONFIG_FB_SIS_315`, including setup/subsequent pairs for copy and solid fill.

`sisALUConv[]` maps fb/GX raster operations to source-based hardware ROP values. `sisPatALUConv[]` maps the same operations for pattern-as-source fills. `myrops[]` limits fb fill rops to the hardware-supported choices used by this implementation. Runtime state comes from `struct sis_video_info` through `info->par`, especially `accel`, `engineok`, `sisvga_engine`, `DstColor`, `video_linelength`, `video_offset`, `SiS310_AccelDepth`, `CommandReg`, and `cmdqueuelength`.

## Control Flow
`sisfb_initaccel()` only initializes the optional acceleration spinlock when enabled. `fbcon_sis_sync()` checks driver state and calls `sisfb_syncaccel()`, which dispatches to the 300 or 315 idle macro. `fbcon_sis_fillrect()` validates framebuffer state, falls back to `cfb_fillrect()` if needed, clips the rectangle to the virtual resolution, translates the color through the pseudo palette for 16/32 bpp, emits family-specific solid-fill commands, and synchronizes. `fbcon_sis_copyarea()` performs similar state checks and clipping, determines copy direction for 300-series overlap handling, emits family-specific copy commands, and synchronizes.

For 300-series hardware, Y coordinates at or above 2048 are converted into base-address offsets and explicit X/Y direction flags are used. For 315-series hardware, source and destination bases include `video_offset`; overlapping tall copies adjust both bases together to avoid confusing the chip's automatic direction logic.

## Dependencies
The source depends on Linux module/kernel/fb/io headers, `sis.h`, and `sis_accel.h`. It uses generic software fallback helpers `cfb_fillrect()` and `cfb_copyarea()`, MMIO command macros from `sis_accel.h`, and Kconfig symbols `CONFIG_FB_SIS_300` and `CONFIG_FB_SIS_315`.

## Integration Points
These functions are installed as fbdev acceleration callbacks by the main SiS driver. They integrate with `struct fb_info`, framebuffer pseudo-palette setup, mode-derived pitch and color-depth state, MMIO mappings, and the engine initialization path that sets `accel` and `engineok`. The source is also the implementation behind the prototypes exposed in `sis.h` and `sis_accel.h`.

## Risks
The code relies on busy-wait idle macros with no timeout, so a wedged engine can hang the caller. Optional spinlocking is disabled by default, which assumes fbcon access is serialized enough for this hardware. Incorrect clipping, pitch, base-offset, or overlap handling can corrupt visible framebuffer memory. ROP translation is intentionally narrow for fills through `myrops[]`, so adding operations requires hardware verification. Family-specific code can be compiled out, leaving dispatch paths dependent on Kconfig alignment.

## Test and Build Signals
Build signals include compiling with 300 support, 315 support, and both together. Runtime signals include accelerated console scrolling and rectangle clears, correct copy behavior for overlapping regions and virtual screens taller than 2048 pixels, correct 8/16/32 bpp fill colors, fallback behavior when acceleration is disabled, and no hangs in `fbcon_sis_sync()`.
