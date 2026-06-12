# Research: sources/linux/include/uapi/misc/mrvl_cn10k_dpi.h

## Purpose
Defines ioctl configuration structures for Marvell CN10K DPI engine parameters.

## Important APIs/data structures
Exports `DPI_MAX_ENGINES`, `struct dpi_mps_mrrs_cfg`, `struct dpi_engine_cfg`, ioctl magic `DPI_MAGIC_NUM`, and ioctls `DPI_MPS_MRRS_CFG` and `DPI_ENGINE_CFG`.

## Control flow
User space sends configuration structs through ioctls to set PCIe MPS/MRRS values or configure DPI engine state for one or more engines.

## Dependencies
Includes `linux/types.h`; ioctl macros come from the UAPI environment.

## Integration points
Used by Marvell CN10K DPI misc drivers and platform management or acceleration setup utilities.

## Risks
Engine counts and configuration values must be range-checked against `DPI_MAX_ENGINES`. Incorrect PCIe sizing can hurt performance or device correctness.

## Test/build signals
Signals include ioctl compile tests, configuration readback or driver debug confirmation, invalid engine index rejection, and workload tests after tuning.
