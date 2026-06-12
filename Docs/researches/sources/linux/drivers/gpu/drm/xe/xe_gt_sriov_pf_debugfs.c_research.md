# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_debugfs.c

## Purpose
Builds PF SR-IOV debugfs layout for GT-level PF and VF controls, provisioning knobs, scheduler group controls, thresholds, runtime/adverse-event views, control commands, and test-only config blobs.

## Important APIs/data structures
Exports `xe_gt_sriov_pf_debugfs_populate` and `xe_gt_sriov_pf_debugfs_register`. Internally it defines debugfs file operations for policy attributes, scheduler group mode/configuration, per-VF control commands, and config blob read/write.

## Control flow
Population creates `gtN` directories under PF/VF SR-IOV tile paths, stores `xe_gt` in `i_private`, infers VFID from parent directories, and conditionally registers PF-only or VF-specific files. Writes acquire runtime PM, call PF config/policy/control helpers, and mark custom provisioning mode on success.

## Dependencies
Depends on Linux debugfs, DRM debugfs helpers, runtime PM guards, PF config/control/migration/monitor/policy/service helpers, GuC scheduler constants, and SR-IOV provisioning state.

## Integration points
Connects admin-facing debugfs files to PF provisioning and lifecycle APIs. Also creates compatibility symlinks and GT debugfs symlinks back into the SR-IOV tree.

## Risks
The dentry parent layout is part of the private-data extraction contract. Unsafe debugfs attributes rely on object lifetime being managed elsewhere. Scheduler group files are registered before policy initialization knows exact group availability.

## Test/build signals
Requires `CONFIG_PCI_IOV` for registration declarations. `CONFIG_DRM_XE_DEBUG` and `CONFIG_DRM_XE_DEBUG_SRIOV` affect `config_blob` access and runtime debug views.
