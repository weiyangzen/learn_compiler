# Research: sources/linux/drivers/gpu/drm/i915/i915_debugfs_params.h

## Purpose
`i915_debugfs_params.h` declares the helper that creates i915 parameter debugfs files.

## Important APIs/Data Structures
- Forward-declares `struct dentry` and `struct drm_i915_private`.
- Declares `struct dentry *i915_debugfs_params(struct drm_i915_private *i915)`.

## Control Flow
The header exposes one setup call. The implementation creates the `i915_params` directory and parameter files under the device debugfs root.

## Dependencies
- Consumers need only forward declarations to call the setup function.
- Implementation depends on debugfs and i915 parameter macros.

## Integration Points
- Used by `i915_debugfs_register()` in `i915_debugfs.c`.
- Provides the parameter subtree that complements the main i915 debugfs files.

## Risks
- The function returns a `dentry *` that may be an error pointer; callers that need the directory must handle that.
- Header guard naming lacks a trailing `_H`, but it is unique within this file set.

## Test/Build Signals
- Build success confirms the declaration matches the implementation.
- Runtime behavior is covered by the `i915_debugfs_params.c` report.
