# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_policy.c

## Purpose
Manages PF GT SR-IOV GuC scheduling policies and scheduler group configuration. It pushes policy KLVs to GuC and maintains local policy state under the PF master mutex.

## Important APIs/data structures
Public APIs set/get `sched_if_idle`, `reset_engine`, `sample_period`, scheduler group mode/support, plus `init`, `sanitize`, `reprovision`, and `print`. Scheduler groups are stored in `xe_gt_sriov_scheduler_groups` with supported modes and per-mode GuC engine masks.

## Control flow
Setters lock the PF master mutex, build KLV payloads, send `GUC_ACTION_PF2GUC_UPDATE_VGT_POLICY`, validate GuC accepted the expected KLV count, then update cached policy. Reprovision optionally sanitizes local state and pushes all policies. Init discovers scheduler group modes after engines exist.

## Dependencies
Depends on GuC CT, GuC buffer helpers, KLV helpers, GuC submit MLRC checks, runtime PM, PF helper mutex/VF count, and GT engine topology macros.

## Integration points
PF debugfs exposes policy knobs. PF config code uses scheduler group mode information for group quota files. Reprovision is used after reset or provisioning refresh.

## Risks
Scheduler groups cannot change while VFs are active and cannot be enabled with registered MLRC queues. Firmware support is version/platform gated. `err |= ...` in reprovision collapses multiple failures to `-ENXIO`.

## Test/build signals
Test GuC firmware version gates, BMG/media scheduler group modes, active VF rejection, MLRC rejection, and reset reprovision paths.
