# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_sysfs.h

## Purpose
Declares PF SR-IOV sysfs setup and VF device-link maintenance APIs.

## Important APIs/Data Structures
The header exposes `xe_sriov_pf_sysfs_init()`, `xe_sriov_pf_sysfs_link_vfs()`, and `xe_sriov_pf_sysfs_unlink_vfs()` for a PF `xe_device`.

## Control Flow
Callers initialize the full `sriov_admin` tree once, then link enabled VF PCI devices after SR-IOV enable and unlink them before or during disable.

## Dependencies
Only forward-declares `xe_device`; implementation supplies kobject and PCI dependencies.

## Integration Points
Included by PF device initialization and VF lifecycle paths that need sysfs administration nodes.

## Risks
The API does not encode PF-only usage or ordering; wrong call order can leave missing kobjects or stale device symlinks.

## Test/Build Signals
Build coverage comes from PF sysfs and lifecycle callers. Runtime checks should verify init before link/unlink and repeated enable/disable cycles.
