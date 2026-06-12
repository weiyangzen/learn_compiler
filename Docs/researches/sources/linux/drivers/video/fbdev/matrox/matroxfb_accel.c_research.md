# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_accel.c

## Purpose
This file installs and implements accelerated fbdev drawing operations for Matrox framebuffers. It configures accelerator registers for the active color depth, replaces generic fbdev `copyarea`, `fillrect`, and `imageblit` callbacks where supported, and falls back to cfb software helpers when acceleration is unsafe.

## Important APIs and Data Structures
The exported entry point is `matrox_cfbX_init(struct matrox_fb_info *minfo)`. Internal drawing helpers include `matrox_accel_bmove()`, `matrox_accel_bmove_lin()`, `matroxfb_copyarea()`, `matroxfb_cfb4_copyarea()`, `matroxfb_accel_clear()`, `matroxfb_fillrect()`, `matroxfb_cfb4_clear()`, `matroxfb_cfb4_fillrect()`, `matroxfb_1bpp_imageblit()`, and `matroxfb_imageblit()`. It uses `struct matrox_accel_data` fields in `minfo->accel` to cache drawing control, opmode, access, and pitch values.

## Control Flow
After each mode set, the base driver calls `matrox_cfbX_init()`. That function starts with software cfb callbacks, checks `FB_ACCELF_TEXT`, selects depth-specific `MACCESS`/`OPMODE`/pitch values, initializes pseudo-palette helpers for 4/8 bpp, optionally swaps in accelerated callbacks, and writes core accelerator registers. Copy and fill operations program drawing registers, start an operation through `M_EXEC`, and wait idle. 4 bpp paths align to byte boundaries and use software byte writes for edge nibbles. Image blits accelerate only 1 bpp glyph-like data and use software for other depths.

## Dependencies
The file depends on Matrox base MMIO register macros, `matroxfb_accel.h`, DAC headers for chip predicates, `matroxfb_misc.h`, fbdev cfb helpers, endian-specific I/O helpers, and optional accelerator locking through `CRITBEGIN`/`CRITEND`.

## Integration Points
`matroxfb_base.c` calls `matrox_cfbX_init()` at the end of `matroxfb_set_par()`. The initialized callbacks live in the per-device `minfo->fbops` and are used by fbcon and fbdev clients. The code also relies on color values prepared by `matroxfb_setcolreg()` in `minfo->cmap`/pseudo palette.

## Risks
Acceleration is sensitive to pitch alignment, 4 bpp nibble alignment, endianness, interleave mode, and chip capabilities such as `srcorg` and `plnwt`. Non-1bpp image data is deliberately handled in software because fbdev logo paths pass misleading depth information. The `mga_fifo()` and `WaitTillIdle()` macros are busy-waiting MMIO operations, so bad hardware state can hang or stall drawing.

## Test and Build Signals
Build signals include the exported `matrox_cfbX_init` resolving into the base driver. Runtime checks should cover scrolling/copy, rectangle fills, glyph rendering, 4/8/16/24/32 bpp modes, acceleration disabled via flags, and fallback paths for unaligned 4 bpp operations and non-1bpp images.
