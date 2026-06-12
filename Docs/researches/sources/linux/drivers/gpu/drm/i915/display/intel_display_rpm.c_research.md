# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_rpm.c

## Purpose
`intel_display_rpm.c` is a display-facing wrapper around the parent device runtime power-management interface. It lets display code acquire and release runtime PM wakerefs without depending directly on parent-driver details.

## Important APIs/data structures
The exported functions mirror the parent RPM operations: `intel_display_rpm_get_raw()`, `intel_display_rpm_put_raw()`, `intel_display_rpm_get()`, `intel_display_rpm_get_if_in_use()`, `intel_display_rpm_get_noresume()`, `intel_display_rpm_put()`, `intel_display_rpm_put_unchecked()`, `intel_display_rpm_suspended()`, `assert_display_rpm_held()`, `intel_display_rpm_assert_block()`, and `intel_display_rpm_assert_unblock()`.

All calls route through `display->parent->rpm`, passing `display->drm` as the device context. Wakerefs are represented by `struct ref_tracker *`, which allows tracking and debugging balanced get/put usage.

## Control flow
There is no local policy logic. Each wrapper dereferences the parent RPM vtable and calls the corresponding operation. The distinction between raw, normal, noresume, and if-in-use gets is implemented by the parent interface, not here.

## Dependencies
The file depends on `drm/intel/display_parent_interface.h` for the parent RPM operation table and on `intel_display_core.h` for `struct intel_display`. It assumes `display->parent` and `display->parent->rpm` are initialized before any wrapper is called.

## Integration points
This file provides the common RPM API for display power domains, AUX transactions, register access paths, and any display code that needs the parent GPU to remain awake. The matching header also provides scoped wakeref macros used by callers to make get/put balancing easier.

## Risks
Because wrappers do not validate function pointers, initialization ordering bugs will become null dereferences. Mismatched get/put usage can leak wakerefs or prematurely allow runtime suspend. `put_unchecked()` and raw get/put variants are explicitly special-case APIs and should stay limited to display power implementation paths.

## Test/build signals
Build signals include successful linkage against the parent interface. Runtime signals include wakeref tracking diagnostics, runtime PM suspend/resume behavior, and assertion failures from `assert_display_rpm_held()` or the block/unblock helpers. Power-management tests should watch for leaked wakerefs and register access while suspended.
