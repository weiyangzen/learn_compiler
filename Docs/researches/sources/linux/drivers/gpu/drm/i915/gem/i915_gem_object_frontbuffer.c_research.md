# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_object_frontbuffer.c

## Purpose

This file bridges GEM objects to the display frontbuffer tracking interface. It creates and references `i915_frontbuffer` wrappers for GEM objects, emits display invalidation/flush notifications, and provides the display-facing frontbuffer interface operations.

## Important APIs and Data Structures

Important functions are `i915_gem_object_frontbuffer_get()`, `i915_gem_object_frontbuffer_ref()`, `i915_gem_object_frontbuffer_put()`, `__i915_gem_object_frontbuffer_flush()`, and `__i915_gem_object_frontbuffer_invalidate()`. It also defines `i915_display_frontbuffer_interface`.

The key structure is `struct i915_frontbuffer`, which embeds `struct intel_frontbuffer`, points back to the GEM object, tracks active writes through `struct i915_active`, carries an RCU head, and uses a kref.

## Control Flow

`i915_gem_object_frontbuffer_get()` first tries RCU lookup. If absent, it allocates a frontbuffer, initializes display frontbuffer state, takes an object ref, initializes active-write tracking callbacks, and installs the pointer under `i915->frontbuffer_lock`. If another thread installed one first, it returns the existing object and frees the new allocation.

The active callbacks take a kref when writes become active and flush the display frontbuffer on retire before dropping the reference. Release clears scanout state, clears the object's RCU frontbuffer pointer, finalizes active tracking, drops the object ref, finalizes display state, and RCU-frees the wrapper.

Flush and invalidate helpers lookup the frontbuffer, call display core `intel_frontbuffer_flush()` or `intel_frontbuffer_invalidate()`, then drop the reference. The exported display interface adapts DRM GEM object callbacks to these GEM-specific helpers.

## Dependencies

The file depends on display frontbuffer core, `display_parent_interface`, GEM object reference/lifetime helpers, GGTT scanout clearing, RCU, kref, and i915 active tracking.

## Integration Points

Domain transitions call frontbuffer invalidate or flush when CPU/GTT writes affect scanout. Display code obtains, refs, puts, tracks, and requests flush-for-display through `i915_display_frontbuffer_interface`.

## Risks

The RCU plus kref lookup must avoid returning an object concurrently being released. The install path must handle duplicate creation without leaking object references. Flush/invalidate notifications are correctness-sensitive for frontbuffer rendering and display updates.

## Test and Build Signals

Build coverage validates display interface signatures. Runtime signals include frontbuffer tracking tests, display pageflip/scanout tests, CPU write invalidation tests, and active-write retirement flush behavior.
