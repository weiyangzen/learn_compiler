# Research: sources/linux/drivers/gpu/drm/xe/xe_tile_sriov_vf.c

## Purpose
Stores and retrieves VF self-configuration for tile-local GGTT base, GGTT size, and LMEM size.

## Important APIs/Data Structures
Exports `xe_tile_sriov_vf_lmem()`, `xe_tile_sriov_vf_lmem_store()`, `xe_tile_sriov_vf_ggtt()`, `xe_tile_sriov_vf_ggtt_store()`, `xe_tile_sriov_vf_ggtt_base()`, and `xe_tile_sriov_vf_ggtt_base_store()`. Data lives in `tile->sriov.vf.self_config`.

## Control Flow
VF configuration query/update paths call the store helpers after receiving provisioning from GuC/PF, and callers read the cached values during GGTT/LMEM setup or migration fixup. GGTT base uses `READ_ONCE`/`WRITE_ONCE`.

## Dependencies
Depends on SR-IOV mode assertions, tile structure, GGTT definitions, and WOPCM/GGTT context documented in the file.

## Integration Points
Used by VF self-configuration, GGTT address shifting after migration, and LMEM sizing logic.

## Risks
Values are trusted cached configuration; stale data after migration or provisioning changes can leave GGTT nodes at the wrong offsets. Only GGTT base uses explicit one-copy access, so callers must provide broader serialization where needed.

## Test/Build Signals
Test VF provisioning query, post-migration GGTT base changes, LMEM quota updates, and repeated migrations on matching platforms.
