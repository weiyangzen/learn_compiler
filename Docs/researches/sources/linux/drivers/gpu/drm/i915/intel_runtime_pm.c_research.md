# Research: sources/linux/drivers/gpu/drm/i915/intel_runtime_pm.c

## Purpose
Implements i915 device-level runtime PM reference handling. It wraps Linux `pm_runtime` calls with i915-specific wakeref accounting, debug leak tracking, and the display-facing `intel_display_rpm_interface`.

## Important APIs/data structures
Exports `intel_runtime_pm_get*()`, `intel_runtime_pm_put*()`, `intel_runtime_pm_enable()`, `intel_runtime_pm_disable()`, and cleanup helpers. The core state is `struct intel_runtime_pm`, especially `wakeref_count`, `available`, `kdev`, `debug`, and the `intel_wakeref_auto` userfault delay.

## Control flow
Get helpers call `pm_runtime_get_sync()`, `pm_runtime_get_if_*()`, or `pm_runtime_get_noresume()`, then increment raw and wakelock counters. Put helpers untrack the debug cookie, decrement counters, mark the device busy, and autosuspend. Enable configures autosuspend, runtime PM availability, and initial ownership transfer. Disable reacquires ownership for the core.

## Dependencies
Depends on Linux runtime PM, `intel_wakeref` ref tracking, `drm_i915_private`, PCI device lookup, and display parent interface callbacks.

## Integration points
Display code reaches this file through `i915_display_rpm_interface`. GEM, GT, PXP, selftests, and uncore paths use the exported get/put wrappers to guard hardware access.

## Risks
Mismatched get/put pairs leak wakerefs or allow hardware access while suspended. Raw refs bypass wakelock assertions. `get_if_active()` semantics are sensitive during system suspend and runtime PM disablement.

## Test/build signals
Debug builds expose ref tracker leak reports. Runtime failures appear as WARNs for suspended HW access, leaked wakerefs at driver release, or `pm_runtime_get_sync()` failures.
