# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_helpers.h

## Purpose
Provides small GT-scoped PF helper wrappers around device-level SR-IOV PF helpers.

## Important APIs/data structures
Defines `xe_gt_sriov_pf_assert_vfid`, `xe_gt_sriov_pf_get_totalvfs`, and `xe_gt_sriov_pf_master_mutex`. All convert `struct xe_gt *` to the parent device before delegating.

## Control flow
The helpers are inline or macro wrappers and contain no runtime branching besides whatever the underlying device-level helpers perform.

## Dependencies
Depends on `xe_gt_types.h` for GT-to-device access and `xe_sriov_pf_helpers.h` for the underlying PF operations.

## Integration points
Used throughout PF control, migration, monitor, debugfs, policy, and service code to keep GT-level code from open-coding device-level helper calls.

## Risks
The wrappers assume the GT belongs to a PF device; callers must still assert or guard PF mode where required.

## Test/build signals
Build failures here usually indicate interface drift in device-level SR-IOV helpers or GT type definitions.
