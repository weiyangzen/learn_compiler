# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_control.c

## Purpose
Implements the PF-side GT SR-IOV VF control state machine. It drives pause, resume, stop, FLR, save, and restore transitions for each VF and translates those transitions into GuC control messages and PF cleanup actions.

## Important APIs/data structures
Public entry points include `xe_gt_sriov_pf_control_pause_vf`, `resume_vf`, `stop_vf`, `prepare_flr`, `trigger_flr`, `sync_flr`, `wait_flr`, migration save/restore trigger/process/finish helpers, `process_guc2pf`, `init`, and `restart`. The core state is `xe_gt_sriov_control_state.state`, a bitmap of `enum xe_gt_sriov_control_bits`, plus a completion and pending-work list link.

## Control flow
Calls set WIP bits, queue the per-GT control worker, and wait for completion where the API is synchronous. The worker repeatedly exits one pending substate at a time, sends GuC commands, processes GuC done events, advances migration packet handling, or blocks on wait states such as `PAUSE_WAIT_GUC`, `SAVE_WAIT_DATA`, and `RESTORE_WAIT_DATA`.

## Dependencies
Depends on GuC CT messaging, SR-IOV PF helpers, PF config sanitization, migration packet queues, monitor FLR reset, PF service reset, and tile/GT topology helpers.

## Integration points
Debugfs control commands call pause/resume/stop. GuC G2H VF state notifications enter through `xe_gt_sriov_pf_control_process_guc2pf`. Migration userspace paths coordinate through the save/restore process helpers and PF migration wait queues.

## Risks
State bits are manipulated without a single global state lock, so ordering depends on atomic bit operations, worker serialization, completions, and GuC event sequencing. Out-of-order GuC events intentionally mark mismatch. Timeouts, `-EBUSY` retry loops, and FLR sync across GuCs are high-risk behavior.

## Test/build signals
Compile coverage requires `CONFIG_PCI_IOV`; verbose state names require `CONFIG_DRM_XE_DEBUG_SRIOV`. Useful runtime signals are SR-IOV debug logs, GuC event handling, pause/FLR timeout messages, and migration wait queue behavior.
