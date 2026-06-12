# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_printk.h

## Purpose
Provides SR-IOV-aware logging macros that prefix Xe device messages with PF or VF context.

## Important APIs/Data Structures
Macros include `xe_sriov_err()`, `xe_sriov_warn()`, `xe_sriov_notice()`, `xe_sriov_info()`, `xe_sriov_dbg()`, and `xe_sriov_dbg_verbose()`. `xe_sriov_printk_prefix()` inspects `xe->sriov.__mode`.

## Control Flow
Call sites pass an `xe_device`; the macro formats a PF/VF prefix and delegates to base `xe_*` logging. Verbose debug logs compile to normal debug only with `CONFIG_DRM_XE_DEBUG_SRIOV`; otherwise they typecheck the device pointer without emitting.

## Dependencies
Depends on `xe_printk.h` and SR-IOV mode values stored in the device.

## Integration Points
Used throughout PF/VF provisioning, service, sysfs, migration, and tile SR-IOV helpers to make logs mode-aware.

## Risks
Using these macros before SR-IOV mode probing can produce an empty prefix or read unset mode state. Verbose debug side effects must not be embedded in arguments because they may compile away.

## Test/Build Signals
Build both with and without `CONFIG_DRM_XE_DEBUG_SRIOV` to catch typechecking and format issues. Runtime logs should show `PF: ` or `VF: ` where appropriate.
