# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_control_types.h

## Purpose
Defines the PF control state model used to represent per-VF lifecycle and migration progress inside a GT.

## Important APIs/data structures
`enum xe_gt_sriov_control_bits` enumerates shared WIP, FLR substates, pause/save/restore/resume/stop substates, terminal state bits, failure bits, and `MISMATCH`. `struct xe_gt_sriov_control_state` holds a bitmap, completion, and worker-list link. `struct xe_gt_sriov_pf_control` owns the work item, pending list, and spinlock.

## Control flow
The implementation sets and clears these bits to drive a cooperative worker state machine. `WIP` gates completion, operation-specific WIP bits scope cleanup, and terminal bits such as `PAUSED`, `STOPPED`, `SAVED`, and `RESTORED` record visible outcomes.

## Dependencies
Uses Linux `completion`, `spinlock`, `workqueue`, bitmap, and list infrastructure.

## Integration points
Embedded per VF through `xe_gt_sriov_metadata.control` and per GT through `xe_gt_sriov_pf.control`.

## Risks
The enum ordering matters because `XE_GT_SRIOV_NUM_STATES` is derived from `MISMATCH + 1`. Adding bits requires updating debug string conversion and auditing worker transitions.

## Test/build signals
State-machine failures surface as mismatch bits, debug dumps, and failed lifecycle calls. Build failures are likely if new enum members are not reflected in debug-only switch handling.
