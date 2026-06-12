# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_config_types.h

## Purpose
`xe_gt_sriov_pf_config_types.h` defines the persistent PF-side data structures used to track resource allocations and scheduling configuration for each VF and PF spare reservations.

## Important APIs and Data Structures
`struct xe_gt_sriov_config` stores a VF's GGTT region, LMEM BO, GuC context ID range, GuC doorbell range, per-scheduler-group execution quantum, per-scheduler-group preemption timeout, scheduling priority, and GuC threshold values. `struct xe_gt_sriov_spare_config` stores PF spare GGTT size, LMEM size, context count, and doorbell count. The file depends on GuC scheduler constants, GGTT node types, and threshold-set dimensions.

## Control Flow
PF config code updates these structures under the PF master mutex as resources are provisioned, released, saved, restored, and replayed after reset. PF spare values are used to keep resources reserved for the PF when estimating or allocating VF resources.

## Dependencies
The type definitions include GuC scheduler ABI, GGTT types, GuC KLV threshold-set types, and forward-declare `struct xe_bo`.

## Integration Points
Embedded in the per-VF metadata array allocated by `xe_gt_sriov_pf.c` and manipulated by `xe_gt_sriov_pf_config.c`. Scheduler-policy and migration code rely on the same stored values through config APIs.

## Risks
The structure mirrors several independent resource managers; stale fields can cause double-release, leaked reservations, or mismatched GuC KLV replay. Array sizes must stay aligned with GuC scheduler groups and threshold indexes.

## Test and Build Signals
Build validates ABI constant availability and structure sizing. Runtime validation comes from provisioning, release, restart, and save/restore tests that compare stored config against actual resource manager state.
