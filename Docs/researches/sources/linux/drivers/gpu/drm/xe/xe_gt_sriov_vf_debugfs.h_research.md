# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_vf_debugfs.h

## Purpose
Declares the VF GT debugfs registration function.

## Important APIs/data structures
Provides `xe_gt_sriov_vf_debugfs_register(struct xe_gt *gt, struct dentry *root)` and forward-declares the required types.

## Control flow
Called by GT debugfs setup for VF devices to create the `vf` debugfs subtree.

## Dependencies
Implementation depends on debugfs and VF diagnostic print helpers.

## Integration points
Connects GT debugfs initialization to VF SR-IOV diagnostics.

## Risks
Unlike some PF headers, this header does not provide a disabled-config stub; call sites must be built only where the implementation is available.

## Test/build signals
Build VF debugfs configurations and inspect that registration links against the implementation.
