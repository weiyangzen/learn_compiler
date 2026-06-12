# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_idle.h

## Purpose
`xe_gt_idle.h` declares GT idle, power-gating, RC6/C6, residency, and diagnostic helpers.

## Important APIs and Data Structures
The header includes `xe_gt_idle_types.h` and declares initialization, C6 enable/disable, power-gating enable/disable, debug print, and residency conversion helpers. It forward-declares `struct drm_printer` and `struct xe_gt`.

## Control Flow
GT init calls `xe_gt_idle_init`; power-management paths call enable/disable helpers; debugfs calls `xe_gt_idle_pg_print`; sysfs and other metrics paths call residency helpers.

## Dependencies
The header depends on `struct xe_gt_idle` definitions from `xe_gt_idle_types.h`.

## Integration Points
`xe_gt.c` and `xe_gt_debugfs.c` consume this interface.

## Risks
C6 helpers require the appropriate memory-access and forcewake conditions as enforced by the implementation. Callers should avoid invoking PF-only behavior on VFs.

## Test and Build Signals
Compilation validates type visibility. Runtime coverage comes from idle sysfs, debugfs `powergate_info`, and suspend/resume power-state tests.
