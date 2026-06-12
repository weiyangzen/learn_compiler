# Research: sources/linux/drivers/gpu/drm/i915/i915_initial_plane.c

## Purpose
This file adapts firmware- or BIOS-programmed initial scanout planes into i915 GEM/VMA state so fbdev and display takeover can preserve the existing framebuffer during driver load.

## Important APIs and Data Structures
The exported object is `i915_display_initial_plane_interface`, which provides `.vblank_wait`, `.alloc_obj`, `.setup`, and `.config_fini`. The core input is `struct intel_initial_plane_config`, carrying the firmware framebuffer, GGTT base, size, memory region, physical base, and resulting VMA.

## Control Flow
`i915_alloc_initial_plane_obj()` asks `initial_plane_vma()` to validate the existing GGTT PTE, create a preallocated GEM object over the backing memory, set cache coherency, preserve tiling metadata, and pin a VMA. It first tries a low GGTT address, reserving the original location to avoid overlapping active scanout PTEs, then falls back to the original base if needed. On success, it initializes the existing Intel framebuffer around the GEM object. `i915_initial_plane_setup()` pins the VMA into plane state, optionally pins a fence, records the surface address, and preserves BIOS swizzle for non-linear modifiers. `config_fini` drops the saved VMA reference.

## Dependencies
It depends on display plane/framebuffer types, GGTT helpers, memory region lookup, LMEM/stolen memory allocation, fbdev stolen-memory policy, GEM object/VMA pinning, and tiling/modifier conversion.

## Integration Points
Display initialization consumes the interface through `drm/intel/display_parent_interface.h`. The file bridges display code to i915 GEM memory management and GGTT binding without exposing those details to generic display takeover logic.

## Risks
The initial PTE must match the expected memory region and address range. Reusing a too-large stolen framebuffer can starve other features, so fbdev policy may discard it. Pinning at a new GGTT address risks overlapping live firmware scanout if the original range is not reserved correctly. Tiled objects require map-and-fenceable placement.

## Test/Build Signals
Build requires the i915 display and GEM helpers named above. Runtime signals include booting with firmware framebuffer preservation, fbdev console handoff, tiled and linear initial buffers, dGfx/local-memory devices, stolen-memory devices, and debug logs indicating whether the initial framebuffer was accepted or discarded.
