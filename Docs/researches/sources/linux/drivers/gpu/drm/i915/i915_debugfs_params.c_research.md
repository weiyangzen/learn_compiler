# Research: sources/linux/drivers/gpu/drm/i915/i915_debugfs_params.c

## Purpose
`i915_debugfs_params.c` creates debugfs files for i915 module/device parameters and implements typed read/write file operations for integer, unsigned integer, boolean-compatible, and string parameters.

## Important APIs/Data Structures
- Public function: `i915_debugfs_params(struct drm_i915_private *i915)`.
- Typed helpers create files for `int`, `unsigned int`, `unsigned long`, `bool`, and `char *` parameters based on `I915_PARAMS_FOR_EACH`.
- `MATCH_DEBUGFS_NODE_NAME()` identifies special parameter files by dentry name.
- `GET_I915()` derives `drm_i915_private` from a pointer to a member inside `i915->params`.
- `notify_guc()` updates GuC global policies across GTs when the `reset` parameter changes and GuC submission is active.

## Control Flow
1. `i915_debugfs_params()` creates an `i915_params` subdirectory under the device debugfs root.
2. It iterates `I915_PARAMS_FOR_EACH`, creating a file for each parameter with a nonzero mode using C11 `_Generic` to pick the correct creator.
3. Read callbacks print the current typed value through `seq_file`.
4. Integer and unsigned write callbacks parse numeric input, falling back to boolean parsing for convenience.
5. Unsigned writes to the `reset` parameter notify GuC; on notification failure, the old value is restored.
6. String writes duplicate user input with `strndup_user(PAGE_SIZE)`, swap the pointer, and free the old string.

## Dependencies
- Uses Linux debugfs, seq_file, user-string parsing, and file operations.
- Depends on i915 params definitions/macros from `i915_params.h`.
- Integrates with GT and GuC helpers through `intel_guc_global_policies_update()`.

## Integration Points
- Called from `i915_debugfs_register()` before other i915 debugfs files are registered.
- Exposes runtime-tunable parameter state for debugging and testing.
- The `reset` parameter path coordinates with GuC submission policy updates.

## Risks
- `debugfs_create_file_unsafe()` is used for scalar parameters, so lifetime must be tied to the i915 device/debugfs lifetime.
- String writes replace pointers and free old values; readers must tolerate concurrent debugfs access according to debugfs expectations.
- The `GET_I915()` macro relies on parameter pointer layout within `struct i915_params` embedded in `struct drm_i915_private`.
- GuC notification failure rollback currently applies only to the `reset` unsigned parameter special case.

## Test/Build Signals
- Build signal is successful expansion of `I915_PARAMS_FOR_EACH` through `_Generic` for all parameter types.
- Runtime tests should verify directory creation, read/write permissions from param modes, numeric and boolean parsing, string replacement, reset parameter GuC rollback on failure, and absence of files for mode `0`.
