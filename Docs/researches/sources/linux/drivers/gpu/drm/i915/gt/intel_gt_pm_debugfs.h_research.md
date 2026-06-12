# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_pm_debugfs.h

## Purpose
This header declares GT PM debugfs registration, frequency dumping, and forcewake-user helpers.

## Important APIs/data structures
It declares `intel_gt_pm_debugfs_register`, `intel_gt_pm_frequency_dump`, `intel_gt_pm_debugfs_forcewake_user_open`, and `intel_gt_pm_debugfs_forcewake_user_release`, with forward declarations for `struct intel_gt`, `struct dentry`, and `struct drm_printer`.

## Control flow
No executable flow is defined here; it provides access to implementation entry points.

## Dependencies
The header is minimal and avoids pulling in debugfs or DRM printer definitions directly.

## Integration points
Core GT debugfs registration includes it, and non-GT debugfs layers can call the forcewake helpers to share the same PM behavior.

## Risks
Forcewake helpers must be paired by callers; the header itself cannot enforce open/release symmetry.

## Test/build signals
Compile coverage validates declaration and implementation consistency. Runtime signals are indirect through debugfs PM file behavior.
