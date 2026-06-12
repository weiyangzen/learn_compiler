# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_pc.h

## Purpose
Declares the public GuC Power Conservation interface for lifecycle, SLPC parameter control, frequency control, power profile control, residency/status reads, and workaround hooks.

## Important APIs/Data Structures
- Lifecycle: `xe_guc_pc_init()`, `xe_guc_pc_start()`, `xe_guc_pc_stop()`.
- Diagnostics and generic params: `xe_guc_pc_print()`, `xe_guc_pc_action_set_param()`, `xe_guc_pc_action_unset_param()`.
- Frequency APIs for actual/current/RP values and min/max get/set.
- Power profile APIs.
- Idle/residency APIs: `xe_guc_pc_c_status()`, `xe_guc_pc_rc6_residency()`, `xe_guc_pc_mc6_residency()`.
- Early/load/unload helpers: `xe_guc_pc_init_early()`, `xe_guc_pc_restore_stashed_freq()`, `xe_guc_pc_raise_unslice()`, flush limit apply/remove.

## Control Flow
No executable code is present. The declared API implies ordering: early RP init can happen before GuC load, then init allocates resources, start enables SLPC, runtime controls query/change frequencies, stop/fini disable runtime changes.

## Dependencies
Includes Linux integer types and forward declares `struct xe_guc_pc` and `struct drm_printer`. `enum xe_gt_idle_state` is referenced through declarations available to includers.

## Integration Points
Used by GuC init, GT idle, PMU, debugfs, power-management code, GSC, OA/RC coordination, and workaround paths that need to constrain frequency.

## Risks
Callers must obey runtime PM/forcewake expectations that are enforced in implementation but not visible in the header. Some functions can return transient `-EAGAIN` or timeout values during GT reset or low-power transitions.

## Test/Build Signals
Build integration spans many subsystems. Runtime tests should cover SLPC start/stop, frequency bounds, power profile selection, and residency reporting.
