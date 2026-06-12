# Research: sources/linux/drivers/gpu/drm/i915/i915_gem.h

## Purpose
This header exposes core GEM lifecycle, GGTT pinning, object unbind, runtime suspend, and debugging/tracing macros used across i915.

## Important APIs/Data Structures
- `I915_GEM_GPU_DOMAINS` groups GPU access domains.
- Early lifecycle: `i915_gem_init_early()`, `i915_gem_cleanup_early()`.
- Work draining: `i915_gem_drain_freed_objects()`, `i915_gem_drain_workqueue()`.
- GGTT pinning: `i915_gem_object_ggtt_pin_ww()` and `i915_gem_object_ggtt_pin()`.
- Unbind: `i915_gem_object_unbind()` plus `I915_GEM_OBJECT_UNBIND_*` flags.
- Main lifecycle: `i915_gem_init()`, driver register/unregister/remove/release helpers, and `i915_gem_open()`.
- Debug macros: `GEM_BUG_ON`, `GEM_WARN_ON`, `GEM_DEBUG_WARN_ON`, `GEM_TRACE*`, `I915_GEM_IDLE_TIMEOUT`, and `GEM_QUIRK_PIN_SWIZZLED_PAGES`.

## Control Flow
The header supplies macro-level control for debug and trace builds. With `CONFIG_DRM_I915_DEBUG_GEM`, `GEM_BUG_ON()` can warn or bug and optionally dump traces; otherwise it compiles to build-time validation only. Trace macros similarly compile to `trace_printk()` or no-ops depending on configuration.

## Dependencies
It includes Linux bug/types, DRM driver definitions, and i915 utility macros. It forward declares private device, object, ww context, GTT view, VMA, and DRM file types.

## Integration Points
The declarations are consumed by driver probe/remove, GEM object and VMA code, display/frontbuffer paths, memory management, and ioctl handlers. The debug macros are used widely as internal invariants and must remain cheap in non-debug builds.

## Risks
Changing unbind or pin flag semantics affects VMA binding, eviction, and object lifetime rules. Debug macros must avoid evaluating invalid expressions in non-debug builds while preserving useful checks in debug builds. Trace macros can be costly when enabled.

## Test/Build Signals
Builds with and without debug/trace configs should compile. GEM selftests and runtime ioctl tests should validate pinning, unbinding, cleanup, and error assertions.
