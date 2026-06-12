# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_power_map.h

## Purpose

This header exposes the initialization and cleanup entry points for the display power-domain to power-well map. It keeps the large platform topology implementation private to `intel_display_power_map.c`.

## Important APIs/Data Structures

- `struct i915_power_domains` is forward-declared as the state object receiving the generated map.
- `intel_display_power_map_init()` allocates and initializes `power_domains->power_wells` for the current platform.
- `intel_display_power_map_cleanup()` frees resources allocated by the init function.

## Control Flow

Callers initialize the core `i915_power_domains` fields first, then call `intel_display_power_map_init()`. On teardown, callers invoke `intel_display_power_map_cleanup()` after hardware power-domain users have been shut down. The header does not expose individual descriptor tables or topology macros.

## Dependencies

There are no included headers beyond the guard; it relies on a forward declaration for `struct i915_power_domains`. The implementation supplies all dependencies on platform data, power-well descriptors, and operation tables.

## Integration Points

`intel_display_power.c` is the primary user. The map init result feeds power-domain refcounting, power-well iteration, direct well lookup, debugfs reporting, and suspend/resume state verification.

## Risks

Because only init and cleanup are exposed, ownership is simple, but callers must still respect lifecycle order. Calling cleanup while any code can iterate `power_domains->power_wells` would leave dangling pointers. Skipping cleanup leaks the per-display allocation.

## Test/Build Signals

Build signal is the prototype match between `intel_display_power.c` and `intel_display_power_map.c`. Runtime signal is successful power-domain initialization on supported platforms and no allocation failure or invalid well access before cleanup.
