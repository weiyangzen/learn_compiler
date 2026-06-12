# Research: sources/linux/drivers/gpu/drm/renesas/shmobile/shmob_drm_kms.c

## Purpose
This file initializes SH-Mobile DRM mode setting and validates framebuffer creation. It maps DRM pixel formats to LCDC register fields, creates CRTC/encoder/connector objects, and configures DRM mode limits.

## Important APIs and Data Structures
Public functions are `shmob_drm_format_info()` and `shmob_drm_modeset_init()`. The `shmob_drm_format_infos` table maps DRM fourcc values to bpp and LCDC register values for RGB and NV YUV formats. `shmob_drm_fb_create()` is the mode-config framebuffer creation hook.

## Control Flow
Format lookup linearly scans the format table. Framebuffer creation rejects unsupported formats, pitch values not aligned to 8 bytes or at least 65536, and YUV buffers where chroma pitch does not match the luma pitch relationship. Modeset init creates mode config, CRTC, encoder, connector, resets mode config, initializes polling, and sets min/max dimensions and mode config callbacks.

## Dependencies
It depends on DRM atomic, GEM framebuffer, probe helpers, local CRTC, driver, plane, KMS, and LCDC register definitions.

## Integration Points
Driver probe calls `shmob_drm_modeset_init()`. Plane programming consumes `shmob_drm_format_info()` metadata. DRM core calls `shmob_drm_fb_create()` when userspace creates framebuffers.

## Risks
Framebuffer validation relies on LCDC pitch limits and YUV plane assumptions. The mode config callbacks are assigned after object creation and reset, so changes to initialization order should be reviewed. Plane behavior is in a separate file not listed in this work item.

## Test and Build Signals
Runtime signals include framebuffer create acceptance/rejection for supported formats, successful CRTC/encoder/connector initialization, KMS polling setup, and modes within the 4095x4095 limit.
