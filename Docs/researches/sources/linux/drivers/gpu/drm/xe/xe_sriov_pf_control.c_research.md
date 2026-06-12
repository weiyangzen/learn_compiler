# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_control.c

## Purpose
Provides device-level PF control operations for pausing, resuming, stopping, resetting, FLR synchronization, and migration save/restore across all GTs.

## Important APIs/Data Structures
- VF control APIs: `pause_vf`, `resume_vf`, `stop_vf`, `reset_vf`, `prepare_flr`, `wait_flr`, `sync_flr`.
- Migration controls: `trigger_save_vf()`, `finish_save_vf()`, `trigger_restore_vf()`, `finish_restore_vf()`.
- Uses GT-level control and migration helpers for actual per-GT operations.

## Control Flow
Most operations iterate all GTs and aggregate errors; some continue after errors and return `-EUCLEAN` to indicate partial failure. Reset triggers FLR on all GTs, then waits on all GTs. Save initializes packet framing, initializes GT migration rings, and triggers save per GT. Finish operations iterate GTs and stop at the first error.

## Dependencies
Depends on Xe device/GT iteration, GT SR-IOV PF control, GT migration helpers, packet save initialization, and SR-IOV logging.

## Integration Points
Called from PF debugfs VF control files and likely sysfs/control paths to orchestrate whole-device VF operations.

## Risks
Multi-GT partial failures are possible and represented coarsely. Save/restore sequencing must match userspace migration data reads/writes; triggering restore before data is produced can fail at GT level.

## Test/Build Signals
Runtime validation involves debugfs control files for VF pause/resume/stop/reset/save/restore and checking all GTs transition consistently.
