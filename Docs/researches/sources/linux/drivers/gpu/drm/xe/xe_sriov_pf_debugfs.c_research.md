# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_debugfs.c

## Purpose
Creates PF debugfs hierarchy for SR-IOV management, per-VF controls, migration data streaming, migration size reporting, and tile-level PF debugfs population.

## Important APIs/Data Structures
- `xe_sriov_pf_debugfs_register()` creates `sriov/`, `pf/`, and `vfN/` directories.
- Root entries include `restore_auto_provisioning` and `lockdown_vfs_enabling`.
- PF entries include `vfs` and `versions` DRM info files.
- VF entries include `pause`, `resume`, `stop`, `reset`, `save`, `restore`, `migration_data`, and `migration_size`.

## Control Flow
Registration stores `xe_device` or VFID in dentry private data and populates root/PF/VF directories. Boolean writes trigger control functions under runtime PM. Save/restore are read/write attributes: write triggers, read finishes. `migration_data` read/write calls PF migration stream functions with nonseekable offset semantics; `migration_size` gets runtime PM and reports total size.

## Dependencies
Depends on Linux debugfs, DRM debugfs helpers, Xe PM, PF control/migration/provision/service helpers, PF VF-id helpers, and tile SR-IOV PF debugfs population.

## Integration Points
This is the debugfs management surface for PF SR-IOV operations and live migration testing/control.

## Risks
Debugfs control files can alter VF execution state and migration flows. Dentry private data encodes VFIDs through pointer casts, so extraction must match registration. Files reject nonzero offsets for writes/streaming to keep operations simple.

## Test/Build Signals
Requires `CONFIG_PCI_IOV` and debugfs. Runtime validation is presence of `sriov/pf` and `sriov/vfN` directories and successful per-VF control/migration file operations.
