# Research: sources/linux/drivers/gpu/drm/i915/i915_debugfs.h

## Purpose
`i915_debugfs.h` declares the i915 debugfs registration and GEM object description helpers, with no-op stubs when debugfs is disabled.

## Important APIs/Data Structures
- Declares `i915_debugfs_register(struct drm_i915_private *dev_priv)`.
- Declares `i915_debugfs_describe_obj(struct seq_file *m, struct drm_i915_gem_object *obj)`.
- Provides static inline empty stubs under `#else` when `CONFIG_DEBUG_FS` is not enabled.

## Control Flow
When debugfs is enabled, callers invoke the real functions from `i915_debugfs.c`. When disabled, calls compile away through inline no-ops.

## Dependencies
- Forward-declares `drm_connector`, `drm_i915_gem_object`, `drm_i915_private`, and `seq_file`.
- Implementation depends on the full debugfs and i915 internals.

## Integration Points
- Device initialization calls `i915_debugfs_register()`.
- Display BO code and other debug printers can call `i915_debugfs_describe_obj()` without depending on debugfs build configuration.

## Risks
- Callers must not rely on side effects when `CONFIG_DEBUG_FS` is disabled.
- Signature changes must be reflected in both real declarations and stubs.

## Test/Build Signals
- Build with and without `CONFIG_DEBUG_FS` validates both paths.
- Runtime signals for real behavior are covered by the `i915_debugfs.c` report.
