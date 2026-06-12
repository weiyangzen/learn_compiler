# Research: sources/linux/drivers/gpu/drm/xe/display/xe_fb_pin.c

## Purpose
This file implements framebuffer BO pinning for Xe display scanout, including normal GGTT mappings, display page-table mappings, rotated/remapped views, VMA reuse, and unpin logic.

## Important APIs/data structures
- `write_dpt_rotated()`, `write_dpt_remapped_linear()`, `write_dpt_remapped_tiled()`, and `write_dpt_remapped()` populate display page-table entries.
- `__xe_pin_fb_vma_dpt()` creates and fills a DPT BO for normal, remapped, or rotated views.
- `__xe_pin_fb_vma_ggtt()` inserts normal or transformed GGTT nodes.
- `__xe_pin_fb_vma()` validates, migrates/validates, pins the BO, and chooses DPT versus GGTT mapping.
- Public compatibility APIs include `intel_fb_pin_to_ggtt()`, `intel_fb_unpin_vma()`, `intel_plane_pin_fb()`, `intel_plane_unpin_fb()`, and `intel_fb_get_map()`.
- `struct i915_vma` from `xe_display_vma.h` tracks BO, DPT, GGTT node, and refcount.

## Control flow
Pinning allocates a VMA, rejects inaccessible dGPU clear-color CCS cases, locks and validates or migrates the BO, pins it, then either creates a DPT BO or inserts a GGTT node. Plane pinning first tries to reuse an old state VMA or fbdev VMA, increments the VMA refcount if reused, and computes the surface address from the GGTT node plus plane offset. Unpin decrements the refcount and, on the final reference, releases DPT or dynamic GGTT resources, unpins the BO, and frees the VMA.

## Dependencies
The file depends on TTM BO reservation/pinning, Intel display framebuffer and plane-state types, i915 GTT view types, Xe BO migration/validation, Xe GGTT helpers, Xe PM guards, Xe validation contexts, and VRAM region metadata.

## Integration points
Shared Intel display plane code calls these i915-named functions to obtain scanout addresses. Initial-plane takeover, fbdev reuse, rotated scanout, remapped views, and dGPU VRAM placement all flow through this implementation.

## Risks
The mapping math uses display pages or tiles in places where byte sizes differ, so unit conversions are critical. Refcount reuse must stay balanced with unpin. On small BAR dGPU systems, clear-color CCS buffers require CPU-accessible VRAM. The file has TODOs about sharing framebuffer mappings and improving DPT traversal.

## Test/build signals
Build signals include successful compilation with Intel display and Xe validation APIs. Runtime signals include successful primary/cursor/overlay plane pinning, rotated and remapped framebuffer scanout, stable fbdev reuse, no TTM pin underflow, and correct cleanup of GGTT nodes and DPT BOs.
