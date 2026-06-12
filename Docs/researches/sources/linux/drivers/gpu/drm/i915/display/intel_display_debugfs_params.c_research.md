# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_debugfs_params.c

## Purpose
This file creates generic debugfs files for i915 display module parameters stored in `display->params`. It supports showing and updating scalar parameter values through type-specific file operations.

## Important APIs/Data Structures
- `intel_display_debugfs_params(struct intel_display *display)`: creates the `<driver>_params` debugfs directory and parameter files.
- Show/open/write helpers for signed int and unsigned int parameters.
- `intel_display_debugfs_create_int()` and `intel_display_debugfs_create_uint()` wrappers around `debugfs_create_file_unsafe()`.
- `_intel_display_param_create_file()` uses C11 `_Generic` to select debugfs creation helpers for `bool`, `int`, `unsigned int`, `unsigned long`, and `char **`.
- `INTEL_DISPLAY_PARAMS_FOR_EACH(REGISTER)` drives the parameter list.

## Control Flow
Registration constructs a directory name from the DRM driver name, reuses an existing directory if found, and iterates the display parameter table. A parameter is skipped when its mode is zero. Read operations print the current value. Write operations parse numeric values first and fall back to boolean parsing for int/uint parameters, returning either the input length or the parse error.

## Dependencies
- Linux debugfs and kernel helpers.
- DRM driver object for the debugfs root and driver name.
- `intel_display_core.h` for `struct intel_display`.
- `intel_display_params.h` for the parameter table and storage layout.

## Integration Points
- Invoked from `intel_display_debugfs_register()` after global display debugfs entries are created.
- Uses the same `display->params` object copied during display-device probe.
- Complements module parameter dumping in display capability debugfs output.

## Risks
- `debugfs_create_file_unsafe()` exposes direct pointers into `display->params`; lifetime is tied to display/device lifetime and debugfs cleanup ordering.
- Generic writes do not perform per-parameter range validation beyond type parsing.
- The `_Generic` mapping must stay synchronized with supported parameter field types.

## Test/Build Signals
- Compile coverage validates `_Generic` type coverage for every parameter in `INTEL_DISPLAY_PARAMS_FOR_EACH`.
- Runtime validation is creation of the driver params directory, readable parameter values, and expected parse behavior for numeric and boolean writes.
