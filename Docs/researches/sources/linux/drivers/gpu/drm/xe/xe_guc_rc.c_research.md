# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_rc.c

## Purpose
Implements GuC Render C-state control. It switches RC6 ownership between host and GuC firmware, handles platforms where GuC RC is skipped, and registers hardware cleanup.

## Important APIs/Data Structures
- `xe_guc_rc_init()` registers cleanup for GuC RC.
- `xe_guc_rc_enable()` enables GuC-controlled RC where applicable.
- `xe_guc_rc_disable()` returns RC control to host and disables host C6.
- `guc_action_setup_gucrc()` sends `GUC_ACTION_HOST2GUC_SETUP_PC_GUCRC` with host or firmware control.

## Control Flow
Init asserts GuC submission is enabled and registers `xe_guc_rc_fini_hw()`. Enable takes GT forcewake, handles PVC by disabling GuC RC, handles `skip_guc_pc` by enabling host C6, otherwise sends firmware-control mode to GuC. Disable sends host-control mode on non-PVC/non-skip paths and then disables host C6. Fini skips wedged devices, takes forcewake, and disables GuC RC.

## Dependencies
Depends on GuC SLPC action ABI, GuC CT, forcewake, GT idle, GT logging, device wedged checks, and runtime PM-related infrastructure.

## Integration Points
Coordinates with `xe_guc_pc.c` because GuC RC mode is controlled through a PC/SLPC H2G action. GT idle code handles host C6 when GuC RC is not used. OA or other users of RC behavior include the header.

## Risks
Forcewake failure returns `-ETIMEDOUT` on enable. Wedged-device cleanup intentionally skips H2G calls. Platform branches for PVC and `skip_guc_pc` must remain aligned with broader PC support policy.

## Test/Build Signals
Runtime signals include successful CT setup action, RC6 residency changes, correct behavior on skip/PVC platforms, and clean shutdown without RC disable warnings. Build validates action constants and helper signatures.
