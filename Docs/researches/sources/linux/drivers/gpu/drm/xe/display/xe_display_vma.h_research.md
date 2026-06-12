# Research: sources/linux/drivers/gpu/drm/xe/display/xe_display_vma.h

## Purpose
This header defines the Xe-backed compatibility `struct i915_vma` used by shared Intel display framebuffer pinning code.

## Important APIs/data structures
- `struct i915_vma` contains a `refcount_t ref`, framebuffer BO pointer `bo`, optional display page table BO `dpt`, and GGTT node pointer `node`.
- Forward declarations cover `struct xe_bo` and `struct xe_ggtt_node`.

## Control flow
There is no executable logic. The structure records the resources acquired by framebuffer pinning and later released by unpin paths.

## Dependencies
It includes `<linux/refcount.h>` and depends on Xe BO and GGTT node definitions in implementation files.

## Integration points
`xe_fb_pin.c`, `xe_initial_plane.c`, and fbdev/display state code use this compatibility VMA to satisfy i915 display interfaces while tracking Xe-specific BO, DPT, and GGTT resources.

## Risks
The structure is a compatibility substitute, not a full i915 VMA. Shared code must only rely on the fields Xe provides. Reference-count correctness controls when BO pins and GGTT/DPT resources are released.

## Test/build signals
Build coverage is display code using `struct i915_vma`. Runtime signals are balanced VMA refcounts, stable framebuffer scanout, and clean unpin without leaking GGTT nodes or DPT BOs.
