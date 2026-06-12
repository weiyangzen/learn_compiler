# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_framebuffer.h

## Purpose
`sun4i_framebuffer.h` declares the framebuffer/mode-config initialization entry point for the sun4i DRM master.

## Important APIs/Data Structures
The single exported declaration is `void sun4i_framebuffer_init(struct drm_device *drm);`, which installs mode config limits, callbacks, and helper functions.

## Control Flow
`sun4i_drv.c` calls `sun4i_framebuffer_init()` during DRM bind after component binding and before polling/registration. Once installed, the callbacks govern framebuffer creation and atomic checking/commit behavior.

## Dependencies
The header depends on `struct drm_device` being visible in including code. The implementation depends on DRM atomic and GEM framebuffer helpers.

## Integration Points
This is the small interface between the DRM master and the mode configuration implementation. It also indirectly enables zpos normalization needed by backend atomic checks.

## Risks
The header exposes only initialization, so callers cannot customize limits or callbacks. Any future mode-config feature must be added in the implementation or through a broader API.

## Test/Build Signals
Compile validation comes from `sun4i_drv.c` including and calling this function. Runtime validation is successful DRM registration with working framebuffer creation and atomic commits.
