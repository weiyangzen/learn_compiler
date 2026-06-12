# Research: sources/linux/drivers/gpu/drm/i915/i915_utils.c

## Purpose
`i915_utils.c` provides small i915 utility functions that need C-file linkage: CI taint reporting, VT-d detection, and Meteor Lake direct stolen-memory access eligibility.

## Important APIs/data structures
Exports are `add_taint_for_CI()`, `i915_vtd_active()`, and `i915_direct_stolen_access()`. They operate on `struct drm_i915_private` and use DRM logging, Linux device IOMMU state, hypervisor detection, uncore register reads, and register constants from `i915_reg.h`.

## Control flow
`add_taint_for_CI()` logs the taint code and return address, then calls `__add_taint_for_CI()`. `i915_vtd_active()` returns true if the device is IOMMU-mapped or if running as a guest. `i915_direct_stolen_access()` checks Meteor Lake, excludes guests, and reads `MTL_PCODE_STOLEN_ACCESS` for the firmware-allowed value before permitting direct GSM/DSM access.

## Dependencies
It depends on Linux device APIs, DRM driver/print helpers, `i915_drv.h`, `i915_reg.h`, and `i915_utils.h`.

## Integration points
CI/selftest infrastructure, memory/stolen access code, and platform workaround code use these helpers.

## Risks
Direct stolen-memory access is platform- and firmware-dependent; allowing it incorrectly can hang hardware. Guest detection conservatively assumes host-enforced VT-d.

## Test/build signals
Build validates platform macros and uncore register definitions. Runtime signals include CI taint logs, IOMMU/guest-dependent paths, and Meteor Lake stolen access behavior.
