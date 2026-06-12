# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_types.h

## Purpose
Defines the aggregate GT-level PF SR-IOV state and per-VF metadata composition.

## Important APIs/data structures
`struct xe_gt_sriov_metadata` groups per-VF config, monitor, control, negotiated ABI version, and migration data. `struct xe_gt_sriov_pf_workers` currently holds a restart work item. `struct xe_gt_sriov_pf` aggregates workers, service, control, policy, spare config, and the `vfs` metadata array.

## Control flow
Initialization code in separate modules fills and operates on substructures; per-VF metadata is indexed by VFID, including index 0 for PF/spare contexts in some paths.

## Dependencies
Includes all PF SR-IOV submodule type headers and Linux types.

## Integration points
This is the common storage layout used by PF control, config, monitor, migration, policy, and service modules.

## Risks
Because many modules index `vfs` by VFID, allocation size and total VF limits must match. Changes to metadata layout can affect memory footprint for every VF on every GT.

## Test/build signals
Build failures indicate type dependency drift. Runtime PF init should validate all submodule initializers agree on VF count and indexing.
