# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fbdev_fb.h

## Purpose
Declares the small helper interface that separates fbdev framebuffer allocation/mapping details from the main fbdev client implementation.

## Important APIs/Data Structures
- Declares pitch alignment, BO create/destroy, `fb_info` fill, and stolen-preference helpers.
- Forward declares `drm_device`, `drm_gem_object`, `drm_mode_fb_cmd2`, `fb_info`, and `i915_vma`.

## Control Flow
No executable logic. The header defines the sequence expected by callers: compute aligned pitch, create BO, create framebuffer around BO, pin VMA, fill fbdev info, destroy on failure or teardown.

## Dependencies
Requires Linux integer types and external DRM/i915 types. The implementation depends on i915 GEM memory backends and fbdev structures.

## Integration Points
Included by `intel_fbdev.c`; useful for isolating allocation policy and mapping code from DRM fb helper orchestration.

## Risks
Signature changes affect fbdev probe paths. The API assumes the caller handles framebuffer creation and VMA pinning around the BO helper calls.

## Test/Build Signals
Compile coverage comes from fbdev emulation builds. Runtime coverage is through fbdev allocation, mapping, and cleanup paths.
