# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_object_frontbuffer.h

## Purpose

This header declares and inlines GEM object frontbuffer tracking helpers. It exposes the `i915_frontbuffer` wrapper, flush/invalidate helpers, reference helpers, tracking adapter, and display frontbuffer interface symbol.

## Important APIs and Data Structures

`struct i915_frontbuffer` contains `struct intel_frontbuffer base`, `struct drm_i915_gem_object *obj`, `struct i915_active write`, `struct rcu_head rcu`, and `struct kref ref`.

The header declares underscored flush/invalidate implementations and wraps them with cheap inline checks. It also declares `i915_gem_object_frontbuffer_get()`, `ref()`, `put()`, `i915_gem_object_frontbuffer_track()`, `i915_gem_object_frontbuffer_lookup()`, and `i915_display_frontbuffer_interface`.

## Control Flow

The inline flush and invalidate helpers only call the out-of-line implementations when `obj->frontbuffer` is non-NULL. `i915_gem_object_frontbuffer_track()` converts i915 wrappers to display-core frontbuffer pointers. `i915_gem_object_frontbuffer_lookup()` uses RCU, `kref_get_unless_zero()`, and pointer revalidation to safely acquire a frontbuffer reference.

## Dependencies

The header depends on Linux kref and RCU APIs, display `intel_frontbuffer`, and GEM object type definitions. It requires object `frontbuffer` state from `struct drm_i915_gem_object`.

## Integration Points

It is included by domain-transition code, object/frontbuffer implementation, and display-facing glue. The inlines are hot-path filters for CPU/GPU writes that usually do not involve frontbuffer objects.

## Risks

Lookup correctness depends on both RCU protection and kref validation. Callers receiving a non-NULL frontbuffer must eventually call `i915_gem_object_frontbuffer_put()`. Missing the inline NULL check in hot paths would add avoidable overhead but not change correctness.

## Test and Build Signals

Compile coverage validates the embedded structure and inline access to object fields. Runtime signals come from display frontbuffer tests and lockdep/RCU validation around concurrent frontbuffer removal.
