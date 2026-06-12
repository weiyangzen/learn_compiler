# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_debugfs.h

## Purpose
Declares PF SR-IOV debugfs registration hooks for GT directories and SR-IOV PF/VF tree population.

## Important APIs/data structures
Provides `xe_gt_sriov_pf_debugfs_register(struct xe_gt *, struct dentry *)` and `xe_gt_sriov_pf_debugfs_populate(struct xe_gt *, struct dentry *, unsigned int)` when PCI IOV is enabled. It forward-declares `struct xe_gt` and `struct dentry`.

## Control flow
Callers use `populate` while building the SR-IOV hierarchy and `register` when adding GT-level symlinks into the normal GT debugfs tree.

## Dependencies
Compile-time dependencies are minimal; implementation relies on debugfs, PF config, policy, monitor, service, and control modules.

## Integration points
The header is consumed by the debugfs initialization path for PF devices.

## Risks
When `CONFIG_PCI_IOV` is disabled only `register` has an empty inline stub in this header, so callers of `populate` must be guarded by configuration or only built when PCI IOV is available.

## Test/build signals
Build matrix should include both PCI IOV enabled and disabled configurations to catch missing guards around `populate`.
