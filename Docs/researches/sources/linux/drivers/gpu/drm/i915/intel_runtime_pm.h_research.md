# Research: sources/linux/drivers/gpu/drm/i915/intel_runtime_pm.h

## Purpose
Declares the i915 runtime PM state container and public wakeref API used to keep the GPU device out of PCI D3 while code touches hardware.

## Important APIs/data structures
`struct intel_runtime_pm` holds atomic wakeref counters, the backing `struct device`, availability flags, lmem userfault tracking, an auto wakeref, and optional debug ref tracking. Inline helpers split `wakeref_count` into raw refs and wakelocks via `INTEL_RPM_WAKELOCK_BIAS`.

## Control flow
Inline assertions check that hardware access is protected by a raw wakeref and usually by a wakelock. The `with_intel_runtime_pm*` macros create scoped get/put loops. In non-debug builds `intel_runtime_pm_put()` maps to `intel_runtime_pm_put_unchecked()`.

## Dependencies
Includes Linux `pm_runtime`, i915 `intel_wakeref.h`, and forward declarations for DRM, device, and display RPM integration.

## Integration points
This header is the shared contract for uncore MMIO access, PXP power transitions, GEM selftests, display RPM callbacks, and any i915 code that must guard register or memory access.

## Risks
The packed counter scheme assumes no overflow across raw and wakelock halves. Disabling wakeref assertions is meant for narrow interrupt and suspend/resume cases; broader use can hide power bugs.

## Test/build signals
Compile-time behavior changes under `CONFIG_DRM_I915_DEBUG_RUNTIME_PM`. Runtime warnings from the inline assertions are primary indicators of missing wakerefs or suspended-device access.
