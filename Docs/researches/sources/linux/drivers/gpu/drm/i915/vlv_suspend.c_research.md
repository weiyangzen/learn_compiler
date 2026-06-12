# Research: sources/linux/drivers/gpu/drm/i915/vlv_suspend.c

## Purpose
This file handles Valleyview/Cherryview GT/Gunit state preservation and wake-control sequencing around S0ix suspend/resume. It saves selected Gunit registers, disables GT wake access safely, and restores state during resume.

## Important APIs/data structures
`struct vlv_s0ix_state` stores saved GAM, MBC, GCP, GPM, display CZ, GT SA CZ, and display 2 CZ register values. Public APIs are `vlv_suspend_init()`, `vlv_suspend_cleanup()`, `vlv_suspend_complete()`, and `vlv_resume_prepare()`. Internal helpers include `vlv_save_gunit_s0ix_state()`, `vlv_restore_gunit_s0ix_state()`, `vlv_wait_for_pw_status()`, `vlv_force_gfx_clock()`, `vlv_allow_gt_wake()`, `vlv_wait_for_gt_wells()`, and `vlv_check_no_gt_access()`.

## Control flow
Initialization allocates saved-state storage on Valleyview only. Suspend completion waits for GT wells to go off, checks context-exists bits, forces the GFX clock on, disables GT wake, saves Gunit state, then releases the forced clock. Resume preparation forces the clock on, restores saved state, re-allows GT wake, releases the clock, checks no illegal GT access occurred, and optionally reinitializes clock gating for runtime-PM resume.

## Dependencies
The file depends on i915 register definitions, GT register headers, uncore read/write/RMW helpers, wait utilities, trace hooks, clock gating, platform checks, and DRM logging.

## Integration points
It participates in i915 suspend/resume and runtime PM paths for VLV/CHV systems and protects state not retained by hardware/P-unit firmware across S0ix.

## Risks
The sequencing is hardware-sensitive. Failing to re-enable GT wake or release forced clocks can leave the platform stuck or power-hungry. The saved register list is intentionally conservative and may become stale if platform setup changes.

## Test/build signals
Runtime signals are successful VLV/CHV S0ix transitions, no timeout errors for power-well status or GFX clock force-on, and correct operation after resume.
