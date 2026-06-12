# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_sysfs.c

## Purpose
Builds the PF-managed SR-IOV sysfs administration tree and implements sysfs attributes for bulk and per-function provisioning plus VF control.

## Important APIs/Data Structures
Exports `xe_sriov_pf_sysfs_init()`, `xe_sriov_pf_sysfs_link_vfs()`, and `xe_sriov_pf_sysfs_unlink_vfs()`. Internal structures wrap kobjects and attributes as `xe_sriov_kobj`, `xe_sriov_dev_attr`, and `xe_sriov_vf_attr`; attributes include `.bulk_profile/*`, `pf/profile/*`, `vfN/profile/*`, and `vfN/stop`.

## Control Flow
Initialization creates `sriov_admin`, PF and VF kobjects, and a PF device symlink. Store callbacks parse sysfs input, take runtime PM, wait for PF readiness, and call provisioning/control helpers. VF link/unlink functions add or remove `device` symlinks for enabled VF PCI devices.

## Dependencies
Depends on Linux kobject/sysfs APIs, DRM managed cleanup, PCI SR-IOV VF lookup, runtime PM guards, PF readiness helpers, provisioning APIs, and PF control stop.

## Integration Points
Provides the user/admin interface that drives `xe_sriov_pf_provision.c` and `xe_sriov_pf_control_*`. It also mirrors PCI VF devices into the PF-specific SR-IOV tree after VFs are enabled.

## Risks
Attribute visibility depends on LMEM/LMTT, DGFX, and GuC priority limitations; incorrect visibility can expose unsupported controls. VF symlink creation is best-effort and returns early on the first missing VF device, so partial link trees are possible.

## Test/Build Signals
Exercise sysfs creation/removal under devm cleanup, bulk and per-VF EQ/PT/priority/VRAM writes, PF-only priority writes, non-LMTT VRAM visibility, VF stop writes, and VF link/unlink around SR-IOV enable/disable.
