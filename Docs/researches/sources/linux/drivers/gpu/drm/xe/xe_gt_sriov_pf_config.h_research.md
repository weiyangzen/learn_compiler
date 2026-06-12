# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_config.h

## Purpose
`xe_gt_sriov_pf_config.h` declares the full PF-side VF provisioning API for GT resources, scheduler parameters, thresholds, save/restore, sanitize, restart, and debug printing.

## Important APIs and Data Structures
The header exposes get/set/fair/bulk APIs for GGTT, GuC contexts, GuC doorbells, and LMEM; locked variants for LMEM and scheduling values; group-aware exec quantum and preempt timeout accessors; scheduling priority and threshold accessors; whole-config fair provisioning, release, sanitize, push, save/restore, GGTT save/restore, empty checks, init/restart, and print helpers. It forward-declares `enum xe_guc_klv_threshold_index`, `struct drm_printer`, `struct xe_gt`, and returns `struct xe_bo *` for LMEM object references.

## Control Flow
Callers configure VF resources through resource-specific setters, optionally use fair/bulk helpers for ranges, save/restore binary provisioning blobs for migration, and call init/restart from PF lifecycle. Locked variants are intended for callers already holding the PF master mutex.

## Dependencies
The header includes only integer types and relies on forward declarations, but the implementation depends on SR-IOV, GuC KLV, GGTT, LMEM, and scheduler subsystems.

## Integration Points
Consumed by PF lifecycle, configfs/sysfs/debugfs, migration, policy, and control code. `xe_gt_sriov_pf.c` calls init and restart; debugfs uses print helpers.

## Risks
The API surface is large and mixes locked and unlocked variants; callers must choose the correct one to avoid deadlocks or missing serialization. Some functions are valid only on main GT, only on PF, or only when LMTT/LMEM exists, and the header relies on implementation assertions/errors for enforcement.

## Test and Build Signals
Compilation validates consumers across SR-IOV modules. Runtime coverage should exercise every resource family and save/restore path. KUnit coverage from the implementation is a direct signal for provisioning edge cases.
