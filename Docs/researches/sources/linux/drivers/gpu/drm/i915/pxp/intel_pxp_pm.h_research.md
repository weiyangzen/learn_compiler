# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_pm.h

## Purpose
Declares PXP power-management lifecycle hooks and provides stubs for non-PXP builds.

## Important APIs/data structures
Forward declares `struct intel_pxp` and exposes suspend prepare, suspend, resume complete, runtime suspend, and runtime resume functions.

## Control flow
Compile-time conditionals select real functions under `CONFIG_DRM_I915_PXP` or no-op inline stubs otherwise.

## Dependencies
Depends only on the PXP config symbol and forward declaration.

## Integration points
Included by i915 PM code that should not need local PXP build guards.

## Risks
No-op stubs mean PM callers must not assume PXP state changes occurred in non-PXP builds.

## Test/build signals
Build config determines real linkage. Runtime behavior is validated through the implementation’s teardown and resume effects.
