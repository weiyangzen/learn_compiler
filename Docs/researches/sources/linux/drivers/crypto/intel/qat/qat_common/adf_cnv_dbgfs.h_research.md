# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_cnv_dbgfs.h

## Purpose
This header declares the add/remove hooks for the CNV debugfs feature.

## Important APIs/Data Structures
The important APIs are `adf_cnv_dbgfs_add()` and `adf_cnv_dbgfs_rm()`; there are no local data structures.

## Control Flow
There is no runtime flow in the header. The paired source implements the real logic, and `adf_dbgfs.c` simply calls these hooks at the right lifecycle moments.

## Dependencies
It depends only on a forward declaration of `adf_accel_dev`.

## Integration Points
It is the narrow interface between the generic debugfs coordinator and the CNV-specific reporting implementation.

## Risks
The main risk is simple build/config mismatch: callers must treat the feature as optional and lifecycle-managed.

## Test/Build Signals
Signals are successful inclusion and linkage. There are no tests in the header.
