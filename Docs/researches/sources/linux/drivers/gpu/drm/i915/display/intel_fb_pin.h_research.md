# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fb_pin.h

## Purpose
`intel_fb_pin.h` declares framebuffer pinning helpers used by plane atomic state code and lower-level framebuffer mapping users.

## Important APIs/data structures
The header forward-declares `struct drm_framebuffer`, `struct i915_vma`, `struct intel_plane_state`, `struct i915_gtt_view`, and `struct iosys_map`. Public functions include `intel_fb_pin_to_ggtt()`, `intel_fb_unpin_vma()`, `intel_plane_pin_fb()`, `intel_plane_unpin_fb()`, and `intel_fb_get_map()`.

## Control flow
Plane code pins a new framebuffer with `intel_plane_pin_fb()` and unpins old state with `intel_plane_unpin_fb()`. Lower-level callers can directly pin a framebuffer object to GGTT with a specific GTT view, alignment, physical alignment, VT-d guard, and fence requirement, then unpin with returned flags.

## Dependencies
The header includes Linux types. The implementation depends on GEM/VMA, DPT, runtime PM, and framebuffer layout helpers.

## Integration points
This API connects the framebuffer layout calculations from `intel_fb.c` to the scanout-address programming in plane code. It also exposes map retrieval for VMA-backed framebuffer access.

## Risks
`intel_fb_pin_to_ggtt()` reports side effects through `out_flags`, so callers must preserve those flags until unpin. Failing to use the matching unpin helper can leak fences, VMA pins, or DPT GGTT pins.

## Test/build signals
Build coverage catches declaration drift. Runtime validation includes modeset/plane tests that repeatedly pin/unpin tiled, linear, DPT, physical, and fenced framebuffers without leaks or stale scanout addresses.
