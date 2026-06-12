# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_dbgfs.h

## Purpose
This header declares the top-level debugfs lifecycle API and compiles it away to inline no-ops when `CONFIG_DEBUG_FS` is disabled.

## Important APIs/Data Structures
Important APIs are `adf_dbgfs_init()`, `adf_dbgfs_add()`, `adf_dbgfs_rm()`, and `adf_dbgfs_exit()`.

## Control Flow
There is no runtime flow in the header. With debugfs enabled, callers use the real implementation; otherwise all hooks are harmless stubs.

## Dependencies
It depends only on the common device type and the build configuration.

## Integration Points
It is the build-configuration boundary between debug instrumentation and the rest of the driver stack.

## Risks
The main risk is assuming observability exists unconditionally. When debugfs is disabled, all hooks become silent no-ops by design.

## Test/Build Signals
Signals are successful compilation under both debugfs-enabled and debugfs-disabled builds. There are no tests in the header.
