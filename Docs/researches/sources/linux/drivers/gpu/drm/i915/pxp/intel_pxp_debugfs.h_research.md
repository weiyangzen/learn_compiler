# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_debugfs.h

## Purpose
Declares or stubs PXP debugfs registration depending on PXP build configuration.

## Important APIs/data structures
Forward declares `struct intel_pxp` and `struct dentry`. Exposes `intel_pxp_debugfs_register()` when `CONFIG_DRM_I915_PXP` is enabled, otherwise defines an empty inline stub.

## Control flow
No runtime control flow beyond the compile-time conditional selecting real registration or no-op stub.

## Dependencies
Depends only on the PXP config symbol and forward declarations.

## Integration points
Included by i915 debugfs setup code to avoid scattering PXP config guards at call sites.

## Risks
In non-PXP builds the no-op can hide missing debugfs expectations; callers must rely on support predicates if they need runtime behavior.

## Test/build signals
Build configuration controls whether debugfs support is linked. Runtime signal is whether `pxp` debugfs entries appear.
