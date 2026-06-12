# Research: sources/linux/drivers/gpu/drm/xe/xe_tile_sriov_pf_debugfs.c

## Purpose
Populates PF SR-IOV debugfs tile directories for PF and VF functions, exposing GGTT/VRAM quotas, spare/provisioned resources, and per-GT SR-IOV debugfs content.

## Important APIs/Data Structures
Exports `xe_tile_sriov_pf_debugfs_populate()`. Internal helpers extract `xe_device`, `xe_tile`, and VFID from debugfs dentry private data. Debugfs attributes `ggtt_quota`/`ggtt_spare` and `vram_quota`/`vram_spare` are generated with setter/getter macros.

## Control Flow
Population creates a `tileN` directory under PF or VF SR-IOV debugfs function nodes, stores the tile pointer, adds quota/spare files, adds PF-only provisioned/available GGTT and VRAM info, and delegates to each GT on the tile for more SR-IOV debugfs files. Setters take runtime PM, wait for PF readiness, update GT config, and switch provisioning to custom mode on success.

## Dependencies
Depends on Linux debugfs, DRM debugfs, runtime PM, SR-IOV PF readiness, provisioning mode setter, GT SR-IOV PF config/debugfs helpers, tile debugfs show helpers, and DGFX/LMTT capability checks.

## Integration Points
Used by PF SR-IOV debugfs tree construction to expose per-tile resource state and manual overrides.

## Risks
The dentry private-data layout is nontrivial and enforced with assertions; any tree layout change must update extraction helpers. Manual debugfs writes switch provisioning to custom mode, which changes VF disable behavior.

## Test/Build Signals
Verify PF and VF debugfs trees on single and multi-tile PFs, quota read/write, LMTT read-only VRAM behavior, custom-mode transition, and per-GT child population.
