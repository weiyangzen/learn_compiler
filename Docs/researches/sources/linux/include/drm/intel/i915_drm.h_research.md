# Research: sources/linux/include/drm/intel/i915_drm.h

## Purpose
Provides legacy Intel i915 DRM helper declarations and chipset register constants for GMCH/stolen-memory discovery and GPU frequency/turbo interactions.

## Important APIs/Data Structures
APIs include `i915_read_mch_val()`, `i915_gpu_raise()`, `i915_gpu_lower()`, `i915_gpu_busy()`, and `i915_gpu_turbo_disable()`. Data constants define GMCH control offsets and masks such as `SNB_GMCH_CTRL`, `I830_GMCH_CTRL`, stolen-memory `GMS` encodings, VGA disable, TSEG settings, and BSM register locations.

## Control Flow
Callers read chipset configuration registers, decode GMS/GGMS/TSEG/BSM fields, and use the helper functions to interact with i915 GPU power or frequency state. The header itself has declarations only.

## Dependencies
Depends on `<linux/types.h>` and kernel-only declarations where the implementation provides these exported helper functions.

## Integration Points
Integrates low-level chipset discovery with DRM/i915 initialization and any consumers that need MCH values or GPU busy/turbo coordination.

## Risks
Register encodings vary by generation, so using the wrong mask or shift can mis-size stolen memory or mis-handle VGA/TSEG state. Helper availability depends on the i915 implementation being linked/exported.

## Test/Build Signals
Build signals are unresolved symbol or prototype mismatches for the helper functions. Runtime signals include correct stolen-memory sizing and stable GPU raise/lower/busy behavior on supported generations.
