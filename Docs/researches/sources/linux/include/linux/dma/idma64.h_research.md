# Research: sources/linux/include/linux/dma/idma64.h

## Purpose
This header provides the public driver-name constant for the Intel LPSS iDMA64 DMA controller.

## Important APIs/Data Structures
`LPSS_IDMA64_DRIVER_NAME` is defined as `"idma64"`.

## Control Flow
Bus glue and driver registration code use the constant as a stable name for matching, logging, or platform device creation.

## Dependencies
The header has no substantial dependencies beyond normal preprocessor use.

## Integration Points
It integrates LPSS platform or ACPI glue with the iDMA64 DMA engine driver by sharing a canonical driver name.

## Risks
Changing the string would break matching or user-visible diagnostics that rely on the established name.

## Test/Build Signals
Signals include compilation of iDMA64 users and successful device/driver matching using the shared name.
