# Research: sources/linux/drivers/gpu/drm/renesas/shmobile/shmob_drm_kms.h

## Purpose
This header declares SH-Mobile KMS initialization and pixel-format metadata used by framebuffer validation and plane programming.

## Important APIs and Data Structures
`struct shmob_drm_format_info` stores DRM fourcc, LCD data format register value, source image format bits, data swap bits, and bits per pixel. `shmob_drm_format_is_yuv()` tests the color-conversion flag in `lddfr`. Declared functions are `shmob_drm_format_info()` and `shmob_drm_modeset_init()`.

## Control Flow
The only inline behavior is the YUV format test macro. All other behavior is implemented in the KMS C file.

## Dependencies
It depends on Linux integer types and local LCDC register definitions where the macro is evaluated by including code.

## Integration Points
KMS uses format info for framebuffer validation, and plane code uses register fields for LCDC scanout configuration.

## Risks
The YUV macro depends on `LDDFR_CC` being visible and on the table setting that bit consistently for YUV formats. Mismatched format metadata would affect both validation and hardware programming.

## Test and Build Signals
Compile coverage comes from KMS and plane code. Runtime signals include correct handling of RGB and NV YUV framebuffers.
