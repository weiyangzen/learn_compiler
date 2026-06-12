# Research: sources/linux/drivers/gpu/drm/xe/xe_tile_sriov_vf_types.h

## Purpose
Defines the VF tile self-configuration structure.

## Important APIs/Data Structures
`struct xe_tile_sriov_vf_selfconfig` stores assigned GGTT base, GGTT size, and LMEM size for a VF on a tile.

## Control Flow
The VF stores PF/GuC-provided values into this structure and later reads them for address-space sizing and migration recovery.

## Dependencies
Depends on Linux integer types.

## Integration Points
Embedded in `struct xe_tile` under the VF SR-IOV union.

## Risks
All fields are plain cached values; synchronization and freshness are the responsibility of the update/read paths.

## Test/Build Signals
Build coverage comes from tile and VF accessors. Runtime tests should verify values after initial provisioning and after migration.
