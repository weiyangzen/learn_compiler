# Research: sources/linux/drivers/gpu/drm/i915/i915_params.h

## Purpose
This header defines the authoritative list and structure for i915 module parameters.

## Important APIs and Data Structures
It defines GuC enable bit masks (`ENABLE_GUC_SUBMISSION`, `ENABLE_GUC_LOAD_HUC`, `ENABLE_GUC_MASK`) and the `I915_PARAMS_FOR_EACH(param)` macro containing each parameter's type, name, default value, and debugfs mode. `struct i915_params` is generated from that macro. It declares global `i915_modparams` and helper functions for dump/copy/free.

## Control Flow
There is no runtime logic, but macro expansion drives initialization, module parameter declaration, debug output, copying, and freeing in `i915_params.c`.

## Dependencies
It depends on Linux cacheline/alignment and type headers, and forward-declares `struct drm_printer`.

## Integration Points
Many i915 subsystems read fields from `i915_modparams` or per-device copies. `i915_pci.c` uses `force_probe`; module init uses `modeset`; GT and firmware code consume GuC/HuC/GSC options.

## Risks
Changing the macro list changes ABI-visible module parameters and internal struct layout. Bools are kept at the end to avoid holes; reordering can affect packing. `char *` parameters require copy/free support.

## Test/Build Signals
Build validates all macro expansions in `i915_params.c`. Runtime checks should verify parameter defaults, sysfs permissions, debug dumps, and config-gated parameter presence.
