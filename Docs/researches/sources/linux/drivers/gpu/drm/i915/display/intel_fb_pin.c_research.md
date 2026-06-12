# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fb_pin.c

## Purpose
`intel_fb_pin.c` pins framebuffer backing objects into GGTT or DPT address spaces for display scanout, handles fences and physical alignment, and computes the final surface address stored in plane state.

## Important APIs/data structures
Exports include `intel_fb_pin_to_ggtt()`, `intel_fb_unpin_vma()`, `intel_plane_pin_fb()`, `intel_plane_unpin_fb()`, and `intel_fb_get_map()`. The implementation works with `drm_framebuffer`, `intel_framebuffer`, `intel_plane_state`, `i915_vma`, `i915_gtt_view`, `intel_dpt`, GEM WW contexts, and plane flags such as `PLANE_HAS_FENCE`.

## Control flow
For non-DPT framebuffers, `intel_plane_pin_fb()` calls `intel_fb_pin_to_ggtt()`, which locks the object, handles physical attachment or LMEM migration, pins pages, pins the object to the display plane with alignment and VT-d guard constraints, optionally installs a fence, and stores a VMA reference. For DPT framebuffers, it pins the DPT object into GGTT, then pins the framebuffer object inside the DPT VM. Finally it precomputes `plane_state->surf` either from a physical DMA address or GGTT offset plus plane surface offset. Unpin reverses the appropriate VMA and DPT pins.

## Dependencies
The file depends on DRM logging, GEM domain/object APIs, i915 VMA APIs, display runtime PM, display types, DPT helpers, framebuffer layout helpers, and plane helpers.

## Integration points
Plane atomic commit paths call pin/unpin around scanout state changes. `intel_fb.c` supplies GTT views, alignments, VT-d guards, DPT usage, and fence requirements. DPT suspend/resume depends on DPT-backed framebuffer mappings established here.

## Risks
Pinning is concurrency-sensitive and uses GEM WW retry/backoff. Runtime PM must cover GGTT PTE/fence programming. Small-bar LMEM, clear-color readback, physical scanout alignment, and DPT VM async binding restrictions are all special cases that can fail modesets if mishandled.

## Test/build signals
Runtime signals include successful plane pinning for GGTT and DPT framebuffers, no WW deadlock failures after retry, correct fence installation on tiled scanout, stable suspend/restore pending pin accounting, and correct `surf` addresses for physical and GGTT-backed planes.
