# Research: sources/linux/drivers/gpu/drm/i915/i915_hwmon.h

## Purpose
This header declares the i915 hwmon lifecycle and power-limit coordination APIs while hiding the implementation when hwmon support is unavailable.

## Important APIs and Data Structures
It forward-declares `struct drm_i915_private` and `struct intel_gt`, includes `linux/types.h` for `bool`, and declares `i915_hwmon_register()`, `i915_hwmon_unregister()`, `i915_hwmon_power_max_disable()`, and `i915_hwmon_power_max_restore()` when `CONFIG_HWMON` is reachable.

## Control Flow
The header has only compile-time control flow. With `IS_REACHABLE(CONFIG_HWMON)`, callers link to the real functions in `i915_hwmon.c`; otherwise, the same calls compile to empty inline functions.

## Dependencies
It depends only on kernel type definitions and the build-time hwmon configuration. The real implementation depends on i915 internals, but this header keeps callers decoupled from those details.

## Integration Points
Driver probe/remove code can unconditionally call register/unregister. Reset or power-management paths can unconditionally call the power-limit disable/restore helpers without local `#ifdef CONFIG_HWMON` blocks.

## Risks
The no-op stubs mean callers must not depend on side effects when hwmon is disabled. The `old` argument in the no-op disable helper is not written, so callers must treat it as meaningful only when the real implementation ran or when restore is also guarded by driver state.

## Test/Build Signals
Compile coverage should include both `CONFIG_HWMON=y/m` and disabled configurations. Link success without unresolved hwmon symbols is the key build signal for the stub path.
