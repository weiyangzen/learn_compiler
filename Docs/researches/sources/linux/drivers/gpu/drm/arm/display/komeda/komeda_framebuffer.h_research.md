# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_framebuffer.h

## Purpose
This header declares Komeda's framebuffer extension and framebuffer helper APIs used by KMS, planes, pipeline validation, and D71 component programming.

## Important APIs/data structures
`struct komeda_fb` embeds `struct drm_framebuffer` and adds `format_caps`, `is_va`, aligned AFBC dimensions, minimum AFBC size, and AFBC payload offset. APIs include `komeda_fb_create()`, `komeda_fb_check_src_coords()`, `komeda_fb_get_pixel_addr()`, and `komeda_fb_is_layer_supported()`.

## Control flow
The header has no executable flow. It defines the object shape passed from DRM framebuffer creation into atomic validation and hardware update.

## Dependencies
It includes DRM framebuffer definitions and Komeda format capability definitions.

## Integration points
KMS mode config points `fb_create` to `komeda_fb_create()`. D71 and generic pipeline code use `to_kfb()` to recover Komeda-specific metadata.

## Risks
Any change to `struct komeda_fb` affects framebuffer lifetime and hardware programming. Consumers assume `format_caps` is non-null for all Komeda framebuffers.

## Test/build signals
Compile signals include successful `to_kfb()` uses. Runtime signals are valid `ADDFB2`, correct AFBC geometry, and correct layer support checks.
