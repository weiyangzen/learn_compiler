# Research: sources/linux/drivers/video/fbdev/wm8505fb_regs.h

## Purpose
This header centralizes register offsets for the WM8505 GOVR display block used by `wm8505fb.c`. It documents the small known subset of color space, framebuffer address, panning, resolution, timing-generator, contrast, DVO, memory-interface, and update registers.

## Important APIs/Data Structures
The file exports preprocessor constants such as `WMT_GOVR_COLORSPACE`, `WMT_GOVR_FBADDR`, `WMT_GOVR_XPAN`, `WMT_GOVR_XRES`, `WMT_GOVR_TG`, and the horizontal/vertical timing offsets. There are no functions or structures; the include guard is `_WM8505FB_REGS_H`.

## Control Flow
There is no runtime control flow. Its constants are consumed by register read/write call sites in the framebuffer driver, especially hardware initialization, timing setup, panning, blanking, and contrast update.

## Dependencies
The header has no includes and depends only on C preprocessor use. Its semantic dependency is the WM8505/WM8650 GOVR register map.

## Integration Points
`wm8505fb.c` uses these offsets with `writel()` against the platform-mapped register base. The timing constants connect devicetree timing conversion to hardware programming.

## Risks
Several comments indicate incomplete knowledge of the register block, including reserved bits and "incompatible" brightness behavior. Incorrect offsets or assumptions can corrupt display state because the driver writes directly to MMIO without register field helpers.

## Test/Build Signals
Compile coverage comes from any build of the WM8505 framebuffer driver. Runtime validation is indirect: framebuffer probe, correct color output, panning, timing, contrast, and blank/unblank behavior demonstrate that these offsets match the target hardware.
