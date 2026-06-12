# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_heartbeat_dbgfs.h

## Purpose
Declares heartbeat debugfs attachment helpers.

## Important APIs/Data Structures
`adf_heartbeat_dbgfs_add` and `adf_heartbeat_dbgfs_rm`.

## Control Flow
No runtime flow in the header.

## Dependencies
Only needs the forward declaration of `struct adf_accel_dev`.

## Integration Points
Included by higher-level debugfs orchestration code.

## Risks
Minimal; the main risk is declaration drift versus the implementation.

## Test/Build Signals
Clean compilation with debugfs management code.
