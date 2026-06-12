# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_params.h

## Purpose

This header defines the display-specific i915 module parameter schema and exposes the helper functions used to copy, dump, and free display parameter state. It centralizes parameter names, C types, defaults, and debugfs permissions in one macro list.

## Important APIs/Data Structures

- `INTEL_DISPLAY_PARAMS_FOR_EACH(param)` is the X-macro table for all display parameters.
- `struct intel_display_params` is generated from the table and contains one field per parameter.
- Parameters include firmware overrides, display power controls, PSR/FBC options, backlight choices, MST enablement, and test toggles.
- `intel_display_params_dump()`, `intel_display_params_copy()`, and `intel_display_params_free()` are the exported lifecycle/diagnostic helpers.

## Control Flow

The header itself has no runtime flow. Its macro table is expanded by `intel_display_params.c` to initialize defaults, register module parameters, dump fields, and manage string ownership. Consumers include the struct definition and read fields directly after driver initialization has copied the global parameter block into device-local state.

## Dependencies

The header requires only `<linux/types.h>` and a forward declaration of `struct drm_printer`. It is intentionally lightweight so display code can include it without pulling in module-parameter or DRM implementation details.

## Integration Points

Power-management code reads `enable_dc` and `disable_power_well`. Display feature code reads fields such as `enable_fbc`, `enable_psr`, `enable_panel_replay`, `enable_dp_mst`, `enable_sagv`, and `enable_dpcd_backlight`. Firmware paths feed DMC and VBT loading. Debugfs code uses the fourth macro argument to decide whether a parameter gets a runtime debugfs file.

## Risks

The enum-like ordering of the macro list is not externally encoded, but its consistency matters because several generated operations assume every field is present in every expansion. Adding a pointer-like type requires updating copy/free logic in the C file. Debugfs permission values should stay aligned with runtime mutability; the comment contract says sysfs write access should be exceptional.

## Test/Build Signals

Compile-time macro expansion is the main build signal. A new parameter should compile through struct generation, default initialization, dumping, copying, freeing, and module parameter registration. Runtime sanity comes from checking the module parameter values and corresponding debugfs exposure match the permissions in the table.
