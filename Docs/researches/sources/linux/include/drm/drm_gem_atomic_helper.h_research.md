# Research: sources/linux/include/drm/drm_gem_atomic_helper.h

## Purpose
`drm_gem_atomic_helper.h` declares plane helpers for GEM-backed framebuffers, especially shadow-buffered planes that need CPU mappings and format conversion during atomic commits.

## Important APIs/Data Structures
`drm_gem_plane_helper_prepare_fb()` prepares a GEM-backed framebuffer for a plane. `DRM_SHADOW_PLANE_MAX_WIDTH` and `_HEIGHT` define typical shadow plane maximums. `struct drm_shadow_plane_state` embeds `drm_plane_state`, format conversion state, framebuffer BO mappings, and data pointers adjusted for offsets. Helper APIs reset, duplicate, destroy, begin/end framebuffer access, and provide simple-display-pipe variants. Macros initialize plane funcs, plane helper funcs, and simple display pipe funcs.

## Control Flow
Atomic plane state duplication copies conversion state, prepare/begin access maps GEM framebuffer objects into kernel address space, update code copies or converts from shadow buffer memory, and end/cleanup unmaps resources. Simple display pipe callbacks follow the same lifecycle with pipe-specific signatures.

## Dependencies
It includes `linux/iosys-map.h`, `drm_format_helper.h`, `drm_fourcc.h`, and `drm_plane.h`, and forward-declares `drm_simple_display_pipe`.

## Integration Points
It integrates with atomic plane callbacks, GEM framebuffer helpers, format conversion helpers, shadow-buffer display drivers, and simple KMS display pipes.

## Risks
Mappings in `map` and adjusted `data` are transitional and should not be exported or blindly duplicated. Begin/end access must be paired or CPU mappings leak. Conversion state lifetime must follow plane state duplication/destruction. Shadow limits are generic, not hardware validation by themselves.

## Test/Build Signals
Tests should cover plane state reset/duplicate/destroy, prepare/begin/end access pairing, framebuffer offsets, multi-plane formats, format conversion state reuse, and simple display pipe callback integration.
