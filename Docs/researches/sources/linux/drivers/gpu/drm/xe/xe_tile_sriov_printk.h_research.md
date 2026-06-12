# Research: sources/linux/drivers/gpu/drm/xe/xe_tile_sriov_printk.h

## Purpose
Combines tile-scoped and SR-IOV-scoped logging prefixes for tile virtualization code.

## Important APIs/Data Structures
Macros include `xe_tile_sriov_err()`, `xe_tile_sriov_notice()`, `xe_tile_sriov_info()`, `xe_tile_sriov_dbg()`, and `xe_tile_sriov_dbg_verbose()`, all routing through SR-IOV logging with tile formatting.

## Control Flow
Callers pass a tile pointer; the macro emits SR-IOV PF/VF context plus `Tile%u:` detail through the underlying Xe logging stack.

## Dependencies
Depends on `xe_tile_printk.h` and `xe_sriov_printk.h`.

## Integration Points
Used by tile-level PF/VF SR-IOV code for diagnostics that need both virtualization role and tile identity.

## Risks
As with both underlying logging systems, tile and SR-IOV mode must be initialized before use for accurate prefixes.

## Test/Build Signals
Build tile SR-IOV users with and without verbose SR-IOV debug enabled; inspect logs for combined PF/VF and tile prefixes.
