# Research: sources/linux/drivers/gpu/drm/xe/xe_tile_sriov_pf_debugfs.h

## Purpose
Declares the PF SR-IOV per-tile debugfs population function.

## Important APIs/Data Structures
The header exposes `xe_tile_sriov_pf_debugfs_populate(struct xe_tile *tile, struct dentry *parent, unsigned int vfid)`.

## Control Flow
PF debugfs setup calls this for each tile under each PF/VF function directory.

## Dependencies
Forward-declares `dentry` and `xe_tile`.

## Integration Points
Used by SR-IOV PF debugfs tree construction.

## Risks
The function assumes the parent directory private data matches the SR-IOV debugfs layout; callers must create the parent tree correctly.

## Test/Build Signals
Compile PF debugfs users and verify per-tile directories appear under PF and VF nodes.
