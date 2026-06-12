# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_printk.h

## Purpose
Provides GT-scoped SR-IOV logging macros that include tile and GT context in device SR-IOV log output.

## Important APIs/data structures
Defines `xe_gt_sriov_err`, `notice`, `info`, `dbg`, and debug-only `xe_gt_sriov_dbg_verbose`. Formatting composes tile SR-IOV and GT printk prefixes.

## Control flow
Macros forward to `xe_sriov_<level>` after converting GT to device. `dbg_verbose` emits only with `CONFIG_DRM_XE_DEBUG_SRIOV`; otherwise it typechecks the GT pointer and compiles away.

## Dependencies
Depends on GT printk, tile SR-IOV printk, and `gt_to_xe`.

## Integration points
Used across PF control, migration, monitor, policy, service, and VF code for consistent SR-IOV diagnostics.

## Risks
Verbose logs are compile-time gated, so state-machine diagnostics may be unavailable in non-debug builds.

## Test/build signals
Build with and without `CONFIG_DRM_XE_DEBUG_SRIOV` to ensure verbose macro call sites remain type-correct.
