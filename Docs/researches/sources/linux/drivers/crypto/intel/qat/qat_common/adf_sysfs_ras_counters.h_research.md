# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_sysfs_ras_counters.h

## Purpose
Declares RAS sysfs lifecycle helpers and counter-manipulation macros used to read, clear, and increment error counters.

## Important APIs/Data Structures
Lifecycle helpers plus `ADF_RAS_ERR_CTR_READ`, `ADF_RAS_ERR_CTR_CLEAR`, and `ADF_RAS_ERR_CTR_INC` macros.

## Control Flow
Header-only macro layer over the `ras_errors` structure.

## Dependencies
Assumes a compatible `ras_errors` layout in `struct adf_accel_dev`.

## Integration Points
Included by both sysfs RAS reporting and the code that updates counters during interrupt handling.

## Risks
Macro misuse can hide type or ordering bugs, especially if the backing counter structure changes.

## Test/Build Signals
Correct RAS counter reporting and compilation across RAS users.
