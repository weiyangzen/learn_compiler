# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_domain.h

## Purpose

This header exposes the cache-level transition API implemented in `i915_gem_domain.c`. Its narrow scope keeps most domain helpers private while allowing other GEM/display code to request global cache-level changes for an object.

## Important APIs and Data Structures

The only declared function is `i915_gem_object_set_cache_level(struct drm_i915_gem_object *obj, enum i915_cache_level cache_level)`. It operates on `struct drm_i915_gem_object` and accepts `enum i915_cache_level`, both forward-declared here to avoid heavy include coupling.

## Control Flow

The header has no executable control flow. Its include guard protects the declaration and its forward declarations. Callers include this header when they need to force an object into `I915_CACHE_NONE`, `I915_CACHE_WT`, `I915_CACHE_LLC`, or another supported cache level.

## Dependencies

It intentionally depends only on type names. The full definitions live in `i915_gem_object_types.h` and related i915 headers, while the implementation pulls in clflush, GTT, VMA, frontbuffer, and platform helpers.

## Integration Points

The primary integration is display preparation, where scanout buffers must be put in a display-coherent cache mode. It is also a boundary for any code that wants to change object cache policy without reaching into object internals.

## Risks

Because this header exposes only the cache-level setter, callers must still satisfy the implementation contract: object reservation locking is required by `i915_gem_object_set_cache_level()`. Misusing the function without locking risks reservation-lock assertions and races with binding or migration.

## Test and Build Signals

Successful kernel builds validate the forward declarations and implementation signature. Runtime behavior is covered indirectly through display-plane pinning, caching ioctl tests, and coherency tests that exercise cache-level changes.
