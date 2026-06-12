# Research: sources/linux/drivers/gpu/drm/i915/i915_panic.c

## Purpose
This file adapts i915 GEM objects to the DRM panic scanout interface, allowing panic-time display code to access framebuffer storage safely.

## Important APIs and Data Structures
The exported `i915_display_panic_interface` supplies `.alloc`, `.setup`, and `.finish`. `intel_panic_alloc()` delegates to `i915_gem_object_alloc_panic()`. `intel_panic_setup()` extracts the Intel framebuffer from `drm_scanout_buffer->private`, gets the GEM object with `intel_fb_bo()`, and calls `i915_gem_object_panic_setup()` with the framebuffer panic tiling. `intel_panic_finish()` calls the GEM finish helper.

## Control Flow
Panic display code allocates panic state, sets it up for a scanout buffer, then finishes it when panic drawing is complete. This file is only the glue layer; object-specific mapping and teardown are handled by GEM helpers.

## Dependencies
It depends on DRM panic types, display framebuffer types, `intel_fb_bo()`, and i915 GEM panic helpers.

## Integration Points
Display-parent code consumes `i915_display_panic_interface` to perform panic rendering without knowing i915 GEM internals.

## Risks
Panic paths run in constrained contexts, so allocation and mapping helpers must be panic-safe. The scanout buffer's `private` pointer must really be an `intel_framebuffer`. Incorrect tiling metadata would corrupt panic rendering.

## Test/Build Signals
Build requires DRM panic support and GEM object panic helpers. Runtime signals include panic-screen test paths or fault-injection exercises that verify allocation, setup, and finish do not sleep unexpectedly or crash.
