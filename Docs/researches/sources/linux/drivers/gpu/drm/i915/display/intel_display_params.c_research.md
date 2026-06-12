# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_params.c

## Purpose

This file materializes the i915 display module-parameter table declared in `intel_display_params.h`. It registers each display parameter as a Linux module parameter, provides human-readable descriptions, and implements helper routines to dump, copy, and free a per-device `struct intel_display_params` snapshot.

## Important APIs/Data Structures

- `static struct intel_display_params intel_display_modparams` is the global read-mostly source of default/runtime module parameter values.
- `intel_display_param_named()` and `intel_display_param_named_unsafe()` wrap `module_param_named*()` plus `MODULE_PARM_DESC()`.
- `intel_display_params_dump()` prints all display parameters through a `struct drm_printer`.
- `intel_display_params_copy()` copies the global parameter block into a caller-owned struct and duplicates `char *` members.
- `intel_display_params_free()` frees only dynamically duplicated parameter members, currently the string parameters.
- `_Generic` dispatch helpers select type-specific print, duplicate, and free behavior for supported parameter types.

## Control Flow

The file first initializes `intel_display_modparams` from the `INTEL_DISPLAY_PARAMS_FOR_EACH()` macro, then expands one module parameter declaration per option. Most parameters use unsafe read-only sysfs exposure because runtime mutation is expected through debugfs rather than sysfs. Dumping iterates the same macro list and prints each field by type. Copying performs a struct assignment followed by per-field duplication for string pointers. Freeing walks the list and releases only fields whose type requires ownership cleanup.

## Dependencies

The implementation depends on Linux module parameter APIs, `kstrdup()`/`kfree()`, `GFP_ATOMIC`, `str_yes_no()`, and DRM printing. Its schema is entirely supplied by `intel_display_params.h`, which keeps declaration, defaults, debugfs permissions, and generated struct fields synchronized.

## Integration Points

The copied parameter set is consumed by the display driver through `display->params`, including power-management options such as `enable_dc` and `disable_power_well`. Debug and diagnostic paths call `intel_display_params_dump()` to expose the effective configuration. String parameters integrate with firmware loading paths for DMC and VBT override files.

## Risks

The X-macro list is the single source of truth; adding a type not covered by `_Generic` will fail or select no correct helper. String ownership is subtle: callers must free only copies made by `intel_display_params_copy()`, not the global module parameter storage. Sysfs permissions are intentionally mostly read-only; accidentally making an unsafe runtime parameter writable can create inconsistencies with debugfs handling.

## Test/Build Signals

Build coverage should catch unsupported parameter types through `_Generic` dispatch and missing struct members from the macro expansion. Runtime signals include successful module parameter parsing, correct output from `intel_display_params_dump()`, and absence of leaks around copied `dmc_firmware_path` and `vbt_firmware` values.
