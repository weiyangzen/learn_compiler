# Research: sources/linux/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_kms.c

## Purpose
This file initializes the DRM KMS mode configuration for the fsl-dcu driver and wires the core atomic mode-config callbacks.

## Important APIs/Data Structures
`fsl_dcu_drm_modeset_init()` is the exported entry point. `fsl_dcu_drm_mode_config_funcs` supplies `drm_atomic_helper_check`, `drm_atomic_helper_commit`, and `drm_gem_fb_create` as the framebuffer creation hook.

## Control Flow
The function initializes mode config, sets min/max dimensions, installs mode-config funcs, creates the CRTC, creates the encoder, creates panel/bridge outputs, resets mode config, and enables KMS helper polling. Any failure jumps to mode-config cleanup and returns the error.

## Dependencies
It depends on DRM atomic helper, GEM framebuffer helper, probe helper, and local CRTC/output creation routines declared in the fsl-dcu headers.

## Integration Points
Called from `fsl_dcu_load()` during DRM registration. It delegates display object creation to `fsl_dcu_drm_crtc_create()`, `fsl_dcu_drm_encoder_create()`, and `fsl_dcu_create_outputs()`. The max dimensions, 2031 by 2047, constrain all user framebuffer/mode validation through DRM mode config.

## Risks
The initialization is all-or-nothing, so connector or bridge discovery failures prevent the whole DRM device from loading. Max width/height are hardware-specific and must stay aligned with DCU timing and layer limits. Helper polling is initialized here but cleaned up by the driver load/unload error paths, so cleanup order must remain consistent.

## Test/Build Signals
Build signal is successful linkage with the CRTC/output implementation. Runtime signals are DRM device registration, connector enumeration, framebuffer creation through GEM helpers, and clean cleanup when any CRTC/encoder/output creation step is forced to fail.
