# Research: sources/linux/drivers/gpu/drm/xe/xe_guc.h

## Purpose

This header declares the public GuC control interface and version helpers for the Xe driver. It lets other subsystems initialize, upload, communicate with, suspend, reset, and inspect the GuC associated with a GT.

## Important APIs/Data Structures

- `MAKE_GUC_VER()`, `MAKE_GUC_VER_STRUCT()`, `MAKE_GUC_VER_ARGS()`, `GUC_SUBMIT_VER()`, `GUC_FIRMWARE_VER()`, and `GUC_FIRMWARE_VER_AT_LEAST()` normalize GuC versions into comparable 8.8.8 integers.
- Lifecycle declarations include init, post-hwconfig init, post-load init, reset, upload, minimal hwconfig load, suspend/resume, softreset, start/stop, and wedge handling.
- Communication declarations include CT/MMIO send helpers, self-config helpers, IRQ handling, notification, and HuC authentication.
- `xe_engine_class_to_guc_class()` maps Xe engine classes to GuC ABI class ids.
- `guc_to_gt()`, `guc_to_xe()`, and `guc_to_drm()` recover parent objects from `struct xe_guc`.
- `xe_guc_fw_version_at_least()` compares loaded firmware release versions.

## Control Flow

Most control flow is implemented in `xe_guc.c`; this header contributes inline mappings and parent-object navigation. Version macros are used throughout GuC setup to gate feature flags and opt-in KLVs. The engine-class mapper centralizes ABI class conversion and warns on invalid input.

## Dependencies

The header includes `xe_gt.h`, `xe_guc_types.h`, `xe_hw_engine_types.h`, and macro helpers. It relies on GuC ABI class constants and firmware version slots contained in `guc->fw.versions.found`.

## Integration Points

This is the common include for submission, ADS, CT, capture, HuC, SR-IOV, PM, debugfs, and other GuC clients. It exposes both blocking CT/MMIO request APIs and lifecycle hooks needed by GT reset and runtime PM flows.

## Risks

Version comparison is only safe because all version components are constrained to 8-bit fields. Callers must use `MAKE_GUC_VER_ARGS()` or compatible helpers rather than ad hoc comparisons. `xe_engine_class_to_guc_class()` returns `-1` through a `u16` on invalid input after warning, so invalid callers can produce a large class id if not stopped by the warning path.

## Test/Build Signals

Compilation validates that declarations match implementations and that ABI constants are visible. Runtime feature gating can be checked by firmware version logs and whether gated paths such as dynamic ICS or extended CAT error opt-ins are enabled only on supported GuC compatibility versions.
