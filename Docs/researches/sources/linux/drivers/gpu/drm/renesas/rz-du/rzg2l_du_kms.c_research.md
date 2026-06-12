# Research: sources/linux/drivers/gpu/drm/renesas/rz-du/rzg2l_du_kms.c

## Purpose
This file initializes RZ/G2L DU mode setting. It defines supported DRM formats, validates framebuffer creation, parses VSP and encoder topology from device tree, creates CRTCs and encoders, and configures DRM mode limits and atomic helpers.

## Important APIs and Data Structures
Public functions are `rzg2l_du_format_info()`, `rzg2l_du_dumb_create()`, and `rzg2l_du_modeset_init()`. Important data includes `rzg2l_du_format_infos`, `drm_mode_config_funcs`, and `drm_mode_config_helper_funcs`. VSP parsing builds temporary node/mask entries for up to `RZG2L_DU_MAX_VSPS`.

## Control Flow
Modeset init initializes mode config, sets max dimensions to 1920x1920, initializes vblank, parses `renesas,vsps`, initializes VSPs, creates the CRTC, discovers encoders from graph endpoints, assigns possible CRTC and clone masks, resets mode config, and initializes polling. Framebuffer creation validates format support and enforces the VSP pitch maximum of 65535 bytes. Dumb-buffer creation aligns pitch based on bits-per-pixel.

## Dependencies
It depends on DRM atomic, GEM framebuffer, VSP, CRTC, encoder, OF graph, and VSP1 device-node APIs. Pixel format mapping depends on V4L2 pixel format constants.

## Integration Points
Driver probe calls `rzg2l_du_modeset_init()`. VSP initialization fills CRTC VSP pointers and pipes. Encoder creation consumes SoC route metadata from `rzg2l_du_device_info`.

## Risks
The `renesas,vsps` property parsing assumes one argument cell and a count matching the number of CRTCs; malformed DT returns `-EINVAL`. Format validation only checks pitch[0], while multi-plane details depend on generic DRM helpers and VSP expectations. No encoders is fatal.

## Test and Build Signals
Signals include accepted/rejected framebuffer creation, VSP phandle parsing, encoder probe defer behavior, mode-config reset, vblank init, and successful atomic commits up to the documented frame-size limit.
