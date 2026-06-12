# Research: sources/linux/drivers/gpu/drm/i915/i915_params.c

## Purpose
This file defines i915 module parameters, their default values, sysfs exposure, dynamic debug class mapping, and helper functions for dumping, copying, and freeing parameter sets.

## Important APIs and Data Structures
`i915_modparams` is the global `struct i915_params` instance initialized from `I915_PARAMS_FOR_EACH`. Macros `i915_param_named` and `i915_param_named_unsafe` register module parameters and descriptions. Public helpers are `i915_params_dump()`, `i915_params_copy()`, and `i915_params_free()`.

## Control Flow
At compile time, `I915_PARAMS_FOR_EACH` expands into defaults and module parameter declarations. Optional parameters are guarded by config checks. `i915_params_dump()` uses C11 `_Generic` dispatch to print each parameter by type. `i915_params_copy()` performs a struct copy, then duplicates any `char *` parameters. `i915_params_free()` frees only dynamically duplicated string members and clears them.

## Dependencies
The file depends on Linux module parameter APIs, DRM printer helpers, string formatting helpers, dynamic debug class mapping, and the parameter list in `i915_params.h`.

## Integration Points
Driver initialization, debugfs, probe gating, and other subsystems read `i915_modparams`. Per-device parameter snapshots can use copy/free helpers to avoid aliasing global string storage.

## Risks
The macro list is the single source of truth; adding a parameter requires correct default, sysfs/debugfs mode, module declaration, and memory semantics. Runtime sysfs writes are generally discouraged; unsafe parameters must be handled carefully. String duplication uses `GFP_ATOMIC`, so allocation can fail silently by leaving a null copied string.

## Test/Build Signals
Build should cover config permutations for optional parameters. Runtime signals include correct `/sys/module/i915/parameters` exposure, accurate dumps, no leaks in copy/free paths, and expected behavior for `force_probe`, reset, GuC, and debug-only flags.
