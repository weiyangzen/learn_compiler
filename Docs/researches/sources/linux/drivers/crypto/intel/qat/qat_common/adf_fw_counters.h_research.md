# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_fw_counters.h

## Purpose
This header exposes the debugfs lifecycle hooks for the firmware-counter feature implemented in `adf_fw_counters.c`.

## Important APIs/Data Structures
- Forward declaration: `struct adf_accel_dev`.
- `adf_fw_counters_dbgfs_add(struct adf_accel_dev *accel_dev)`.
- `adf_fw_counters_dbgfs_rm(struct adf_accel_dev *accel_dev)`.

## Control Flow
There is no executable logic here. Control flow is defined by callers that add the debugfs node during device bring-up and remove it during teardown.

## Dependencies
The header intentionally keeps dependencies light by forward-declaring `struct adf_accel_dev` instead of including a full device header.

## Integration Points
This file is the public contract for any QAT common code that wants to register or unregister the firmware-counter debugfs file. It pairs directly with the implementation in `adf_fw_counters.c`.

## Risks
Because it only declares functions, the main risk is interface drift: if the implementation changes ownership or lifetime expectations without the declaration and callers staying aligned, debugfs cleanup bugs would surface elsewhere.

## Test/Build Signals
The small surface area and include guard show it is meant to be a low-level internal driver header. Successful build coverage comes from any compilation unit that includes it and links against the corresponding implementation.
