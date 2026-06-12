# Research: sources/linux/drivers/gpu/drm/armada/armada_fb.h

## Purpose
Declares the Armada framebuffer wrapper and framebuffer creation interfaces.

## Important APIs/Data Structures
- `struct armada_framebuffer` embeds a DRM framebuffer and stores hardware format/config bytes.
- `drm_fb_to_armada_fb()` converts DRM framebuffer pointers to Armada framebuffers.
- `drm_fb_obj(fb)` returns the first GEM object as an Armada GEM object.
- Declares `armada_framebuffer_create()` and `armada_fb_create()`.

## Control Flow
There is no standalone runtime flow. The conversion macros and declarations support framebuffer creation and later plane scanout programming.

## Dependencies
- DRM framebuffer type definitions.
- Armada GEM object definitions are expected through including implementation files.

## Integration Points
- `armada_fb.c` implements the declared functions.
- Plane and CRTC-related code can use the wrapper to access hardware format bits.
- `armada_drv.c` registers `armada_fb_create()` as the mode-config callback.

## Risks
- `drm_fb_obj(fb)` assumes the first GEM object is present and is an Armada GEM object.
- Hardware format state is stored outside DRM core format info, so creation and scanout programming must stay in sync.

## Test/Build Signals
- Build catches mismatched declarations.
- Runtime signs of mismatch include incorrect plane format programming or framebuffer creation failures.
