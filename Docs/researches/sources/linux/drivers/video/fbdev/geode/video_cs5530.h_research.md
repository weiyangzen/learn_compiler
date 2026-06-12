# Research: sources/linux/drivers/video/fbdev/geode/video_cs5530.h

## Purpose
This header exposes the CS5530 video operation table and defines the register offsets and bit masks used by the GX1 CS5530 video-output implementation.

## Important APIs/data structures
- `extern const struct geode_vid_ops cs5530_vid_ops` is the public operation table consumed by `gx1fb_core.c`.
- `CS5530_VIDEO_CONFIG`, `CS5530_DISPLAY_CONFIG`, and related offsets name the CS5530 video MMIO registers.
- `CS5530_VCFG_*` masks describe video input/overlay fields.
- `CS5530_DCFG_*` masks describe display enable, sync, DAC, flat-panel power/data, polarity, delay, DDC, and 16-bit output settings.

## Control flow
There is no runtime flow in the header. The definitions are consumed by `video_cs5530.c`, which reads and writes `CS5530_DISPLAY_CONFIG` and `CS5530_DOT_CLK_CONFIG` during mode setting and blanking.

## Dependencies
The header assumes `struct geode_vid_ops` is visible to includers through `geodefb.h`. It has no direct Linux includes of its own.

## Integration points
The main integration point is the `cs5530_vid_ops` symbol assigned into `struct geodefb_par` by GX1 core probe. The register constants encode the contract between the GX1 fbdev driver and the CS5530 video BAR mapped by `gx1fb_core.c`.

## Risks
Bit definitions are low-level hardware contracts; a wrong mask affects sync, DAC, panel power, or DDC lines. The file exposes many video-overlay bits that are not used by the current CS5530 implementation, so future use needs hardware validation.

## Test/build signals
Compilation of `video_cs5530.c` verifies the offsets and masks are syntactically available. Runtime display bring-up and blank/unblank testing verify that the masks align with the actual CS5530 hardware.
