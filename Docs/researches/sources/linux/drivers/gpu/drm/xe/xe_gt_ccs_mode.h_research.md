# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_ccs_mode.h

## Purpose
`xe_gt_ccs_mode.h` declares CCS mode programming and sysfs initialization helpers and defines the predicate for whether CCS mode is meaningful on a GT.

## Important APIs and Data Structures
The header declares `xe_gt_apply_ccs_mode` and `xe_gt_ccs_mode_sysfs_init`. The inline `xe_gt_ccs_mode_enabled` returns true when more than one compute engine instance is present through `CCS_INSTANCES(gt)`.

## Control Flow
Callers use the predicate to skip single-CCS platforms, initialize sysfs only when applicable, and apply a stored `gt->ccs_mode` during GT init or restart.

## Dependencies
The header includes Xe device, GT, GT type, and platform type definitions because the predicate relies on GT engine masks and helper macros.

## Integration Points
`xe_gt.c` invokes both exported functions. Other GT code can use the predicate to gate CCS-mode-specific behavior.

## Risks
The predicate is topology-based and does not check SR-IOV VF state; callers still need to apply VF policy where relevant. It also assumes engine masks are populated before use.

## Test and Build Signals
Compilation validates macro visibility. Runtime coverage comes from platforms with one versus multiple CCS engines and from sysfs creation gating.
