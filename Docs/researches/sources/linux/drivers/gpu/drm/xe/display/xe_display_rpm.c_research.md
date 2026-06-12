# Research: sources/linux/drivers/gpu/drm/xe/display/xe_display_rpm.c

## Purpose
This file implements the Xe runtime-power-management callbacks required by the Intel display parent interface.

## Important APIs/data structures
- `xe_display_rpm_get()` and `xe_display_rpm_get_if_in_use()` acquire Xe runtime PM references.
- `xe_display_rpm_put()` and `xe_display_rpm_put_unchecked()` release them.
- `xe_display_rpm_suspended()` reports runtime-suspended state.
- Assert/block helpers map shared display RPM assertions to Xe PM helpers.
- `xe_display_rpm_interface` publishes the callback table.

## Control flow
Callbacks convert DRM device pointers to `xe_device`, then call Xe PM runtime get/put or assertion helpers. The get paths use tracked wakerefs, and put paths release the matching reference.

## Dependencies
The file depends on the Intel display parent interface, display RPM declarations, Xe device types, and Xe PM runtime APIs.

## Integration points
Shared display code uses this interface when it needs device power for register access, modeset operations, DMC operations, or hotplug handling under Xe.

## Risks
Runtime PM reference tracking must be balanced. Unchecked put paths are intentionally lower-level and can hide mismatches if used incorrectly. Assertions must match actual power state or register access can happen while suspended.

## Test/build signals
Build signals are linkage of `xe_display_rpm_interface`. Runtime signals include balanced wakeref debug tracking, no display MMIO while suspended, and clean runtime suspend/resume under hotplug and modeset activity.
