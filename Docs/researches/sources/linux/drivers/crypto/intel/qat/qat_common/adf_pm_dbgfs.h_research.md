# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pm_dbgfs.h

## Purpose
Declares PM debugfs attach/detach helpers.

## Important APIs/Data Structures
`adf_pm_dbgfs_add` and `adf_pm_dbgfs_rm`.

## Control Flow
No runtime flow.

## Dependencies
Only forward declares the device type.

## Integration Points
Included by debugfs orchestration or PM-capable device code.

## Risks
Minimal.

## Test/Build Signals
Clean build integration.
