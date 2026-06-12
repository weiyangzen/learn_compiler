# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_debugfs.h

## Purpose
Declares SR-IOV PF debugfs registration with a non-PCI-IOV stub.

## Important APIs/Data Structures
- `xe_sriov_pf_debugfs_register(struct xe_device *xe, struct dentry *root)` registers the PF debugfs tree when PCI IOV is enabled.

## Control Flow
No implementation is present except a no-op stub for builds without `CONFIG_PCI_IOV`.

## Dependencies
Forward-declares `dentry` and `xe_device`.

## Integration Points
Called from the Xe debugfs setup path for PF devices.

## Risks
In non-PCI-IOV builds no debugfs PF hierarchy is created. Callers should gate with PF mode or tolerate the stub.

## Test/Build Signals
Both PCI IOV and non-PCI-IOV builds should compile; runtime signal is debugfs hierarchy creation on PF.
