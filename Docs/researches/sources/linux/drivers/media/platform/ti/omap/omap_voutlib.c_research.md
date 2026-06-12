# Research: sources/linux/drivers/media/platform/ti/omap/omap_voutlib.c

## Purpose
Provides shared utility functions for OMAP video-output crop/window validation, default format geometry, low-level contiguous page allocation used by VRFB shadow buffers, and DSS version checks.

## Important APIs/data structures
- Geometry helpers: `omap_vout_default_crop()`, `omap_vout_try_window()`, `omap_vout_new_window()`, `omap_vout_new_crop()`, and `omap_vout_new_format()`.
- Buffer helpers: `omap_vout_alloc_buffer()` and `omap_vout_free_buffer()`.
- DSS version helpers: `omap_vout_dss_omap24xx()` and `omap_vout_dss_omap34xx()`.
- Uses standard V4L2 geometry structures: `struct v4l2_pix_format`, `struct v4l2_framebuffer`, `struct v4l2_rect`, and `struct v4l2_window`.

## Control flow
- Format changes call `omap_vout_new_format()`, which chooses a default centered crop constrained by the framebuffer size and centers the display window.
- Window changes call `omap_vout_try_window()` to clip a requested window to the framebuffer and then adjust crop dimensions according to OMAP24xx or OMAP34xx scaling limits.
- Crop changes call `omap_vout_new_crop()`, which clips the crop to the input image, enforces even dimensions, adjusts scaling ratios and output window dimensions, then applies family-specific downscale and line-buffer constraints.
- Buffer allocation rounds size to pages, allocates an order-based contiguous page block, marks pages reserved, and returns both virtual and physical addresses. Freeing clears reserved bits and frees the same order.

## Dependencies
Depends on V4L2 geometry types, Linux page allocation and DMA mapping headers, and OMAP DSS version queries from `omapfb_dss.h`. Symbols are exported with `EXPORT_SYMBOL_GPL` for the geometry helpers.

## Integration points
`omap_vout.c` uses geometry helpers for format, crop, and overlay ioctls. `omap_vout_vrfb.c` uses the allocation helpers for VRFB shadow buffers. Scaling constraints integrate directly with DSS generation detection.

## Risks
Integer division in scaling checks can hide fractional ratios, and the OMAP24xx/34xx constraints are encoded directly in this shared helper. The allocation helper returns a 32-bit physical address through `u32`, which matches legacy OMAP expectations but is not a generic DMA-safe interface. `omap_vout_free_buffer()` assumes a nonzero valid allocation and matching size from allocation.

## Test/build signals
Build should export symbols without unresolved references when vout/VRFB are enabled. Runtime signals include `VIDIOC_TRY/S_FMT` and selection calls clipping as expected, even crop/window dimensions, correct behavior on OMAP24xx versus OMAP34xx scaling limits, and no leaks or page-state warnings around VRFB buffer allocation/free.
