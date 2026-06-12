# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_policy_types.h

## Purpose
Defines PF GT SR-IOV policy storage, especially GuC scheduling policy state and scheduler group modes.

## Important APIs/data structures
`enum xe_sriov_sched_group_modes` defines disabled and media-slice scheduler grouping. `struct xe_gt_sriov_scheduler_groups` stores maximum group count, supported mode mask, active mode, and per-mode `guc_sched_group` arrays. `struct xe_gt_sriov_guc_policies` stores booleans, sample period, and scheduler groups.

## Control flow
Policy code populates supported modes during init, changes `current_mode` only after successful GuC provisioning, and sanitizes values to defaults on reset.

## Dependencies
Depends on GuC scheduler ABI for `struct guc_sched_group` and constants such as `GUC_MAX_ENGINE_CLASSES`.

## Integration points
Embedded in `xe_gt_sriov_pf.policy`; read by debugfs and policy provisioning code.

## Risks
Enum additions require switch updates in policy/debugfs. Group array ownership is DRM-managed in policy init and must outlive debugfs consumers.

## Test/build signals
Scheduler group mode expansion should trigger compile warnings in exhaustive switches and requires new debugfs string handling.
