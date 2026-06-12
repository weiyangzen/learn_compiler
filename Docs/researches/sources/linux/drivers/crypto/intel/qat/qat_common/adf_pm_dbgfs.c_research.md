# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pm_dbgfs.c

## Purpose
Creates a simple debugfs file that exposes platform-specific power-management status text if the hardware PM layer provides a printer callback.

## Important APIs/Data Structures
Public helpers are `adf_pm_dbgfs_add` and `adf_pm_dbgfs_rm`; internal file op `pm_status_read` delegates to `pm.print_pm_status`.

## Control Flow
Add checks `pm.present` and `pm.print_pm_status` before creating `pm_status`. Reads fetch `accel_dev` from the inode and call the hardware PM formatter. Remove drops the dentry and clears the pointer.

## Dependencies
Depends on the power-management sub-structure embedded in `adf_accel_dev` and the generic debugfs API.

## Integration Points
Expected to be called from global debugfs setup alongside heartbeat and telemetry debugfs registration.

## Risks
The logic is small; the main risk is that hardware-specific `print_pm_status` must obey userspace read semantics.

## Test/Build Signals
Presence of `pm_status` and meaningful output when PM is present are the validation signals.
