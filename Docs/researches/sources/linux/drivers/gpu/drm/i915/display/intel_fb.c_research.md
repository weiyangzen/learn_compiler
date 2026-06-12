# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fb.c

## Purpose
`intel_fb.c` implements Intel framebuffer format/modifier knowledge, layout validation, tile geometry, plane offset math, GTT view generation, framebuffer initialization, dirty handling, and user framebuffer creation.

## Important APIs/data structures
The file defines modifier descriptors in `struct intel_modifier_desc`, CCS format override tables for SKL/Gen12/flat CCS, and many exported helpers from `intel_fb.h`: modifier classification, plane modifier list generation, CCS plane mapping, tile dimensions, aligned offsets, rotation/remap info sizing, `intel_fill_fb_info()`, `intel_fb_fill_view()`, `intel_plane_compute_gtt()`, `intel_framebuffer_init()`, `intel_user_framebuffer_create()`, `intel_framebuffer_create()`, and `intel_fb_bo()`.

## Control flow
Modifier helpers map DRM modifiers to plane capabilities, generation ranges, CCS aux-plane masks, and format overrides. Framebuffer initialization validates object type/size, format/modifier compatibility, pitches, offsets, CCS alignment, stride limits, and minimum alignment, then registers DRM framebuffer funcs. Layout code converts offsets to x/y, aligns offsets to tile/block constraints, builds normal/rotated/remapped GTT views, and computes VT-d guard pages. Plane GTT computation decides whether remapping is needed for rotation, stride constraints, or DPT-friendly views. Dirty handling waits on reservation fences before flushing frontbuffer bits.

## Dependencies
The file depends on DMA fences/reservations, DRM GEM/blend/modeset helpers, display core/types/utilities, buffer-object helpers, parent AUX CCS capability, frontbuffer tracking, and plane helpers.

## Integration points
Plane code uses computed views and offsets for scanout. `intel_fb_pin.c` pins the views produced here. User framebuffer ioctls enter through `intel_user_framebuffer_create()`. Frontbuffer invalidation/flush integrates with dirty framebuffer handling.

## Risks
This file is dense with hardware layout rules. Modifier generation ranges, AUX CCS layout, clear-color planes, tile size, stride alignment, and offset conversion must agree with hardware. User-provided framebuffer metadata is hostile input; missed validation can cause out-of-bounds scanout or GPU/display faults.

## Test/build signals
Runtime signals include IGT framebuffer/modifier tests, rotation and remapping tests, CCS/clear-color scanout, dirtyfb behavior with fences, and successful modesets across linear, X/Y/Yf/4-tiled, DPT, and AUX CCS modifiers.
