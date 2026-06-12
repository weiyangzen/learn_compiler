# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_sysfs_ras_counters.c

## Purpose
Exposes RAS error counters and a reset control through sysfs when RAS counting is enabled on the device.

## Important APIs/Data Structures
Sysfs attributes `errors_correctable`, `errors_nonfatal`, `errors_fatal`, and write-only `reset_error_counters`; lifecycle helpers `adf_sysfs_start_ras` and `adf_sysfs_stop_ras`.

## Control Flow
Show handlers read atomic/error-counter state via macros. Reset only accepts the exact string `1
`. Start clears counters, adds the sysfs group, and records that it was created; stop removes the group if present and clears counters again.

## Dependencies
Uses the RAS counter macros from `adf_sysfs_ras_counters.h` and the `ras_errors` bookkeeping embedded in the device structure.

## Integration Points
Hooked into `adf_init.c` start/stop after debugfs and algorithm registration.

## Risks
Counters are straightforward, but sysfs exposure depends on accurate `enabled` and `sysfs_added` flags to avoid leaking stale entries or missing clear operations.

## Test/Build Signals
Counter values changing with injected/real errors and reset-to-zero behavior are the main runtime signals.
