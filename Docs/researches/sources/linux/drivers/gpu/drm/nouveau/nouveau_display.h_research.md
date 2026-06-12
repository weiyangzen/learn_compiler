# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_display.h

## Purpose
Declares the common Nouveau display abstraction, framebuffer entry points, lifecycle hooks, vblank/scanout APIs, HDMI helper, layout decoding, and dumb-buffer creation.

## Important APIs/Data Structures
`struct nouveau_display` contains backend private data and callbacks, `struct nvif_disp`, DRM properties for dithering/underscan/procamp, saved suspend atomic state, and supported format modifiers. Public APIs include `nouveau_display_create/destroy/init/fini/suspend/resume`, `nouveau_display_hpd_resume`, `nouveau_display_vblank_enable/disable`, `nouveau_display_scanoutpos`, `nouveau_display_dumb_create`, and framebuffer helpers.

## Control Flow
The common driver creates the structure, then generation-specific backends fill callbacks and private data. Higher-level DRM paths call lifecycle hooks during probe/remove and PM transitions, while framebuffer creation uses the exported validation routines.

## Dependencies
Includes Nouveau driver state, nvif display, and DRM framebuffer types. It forward-declares DRM format info.

## Integration Points
Used by `nouveau_drm.c`, `nouveau_connector.c`, generation-specific display code, GEM framebuffer creation, and HDMI encoder paths.

## Risks
Backend callbacks are required for most lifecycle operations, so partially-created display objects must be unwound carefully. Property pointers may be NULL on unsupported generations and callers must check before attaching them.

## Test/Build Signals
Compile all display users and generation-specific backends. Runtime validation includes probe/destroy, PM suspend/resume, framebuffer creation, and connector property exposure by generation.
