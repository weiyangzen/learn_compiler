# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_monitor_types.h

## Purpose
Defines per-VF GT monitoring storage for PF SR-IOV adverse events.

## Important APIs/data structures
`struct xe_gt_sriov_monitor` contains `guc.events[XE_GUC_KLV_NUM_THRESHOLDS]`, one counter per known GuC threshold.

## Control flow
The monitor implementation increments counters on GuC adverse event notifications and zeroes them on FLR.

## Dependencies
Depends on `xe_guc_klv_thresholds_set_types.h` for the threshold count.

## Integration points
Embedded in `xe_gt_sriov_metadata.monitor` for each VF and printed by PF debugfs.

## Risks
The array size must stay aligned with threshold key/index mapping helpers.

## Test/build signals
Build failures indicate threshold type header drift; runtime checks should confirm counters reset after FLR.
