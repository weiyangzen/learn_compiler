# Research: sources/linux/drivers/firmware/samsung/exynos-acpm-pmic.h

## Purpose
This private header declares the ACPM PMIC helper functions used by the Exynos ACPM core driver to populate PMIC operation callbacks.

## Important APIs/Data Structures
The header declares single-register read/write/update functions and bulk read/write functions. All functions take an `acpm_handle`, ACPM channel ID, PMIC type, register, PMIC channel, and operation-specific buffers or values.

## Control Flow
There is no runtime control flow. The declarations allow `exynos-acpm.c` to assign helper implementations from `exynos-acpm-pmic.c` into the protocol handle ops.

## Dependencies
The header depends on Linux types and a forward declaration of `struct acpm_handle`. The corresponding implementation depends on `acpm_do_xfer()` and ACPM command encoding.

## Integration Points
`exynos-acpm.c` includes this header during operation setup. Client drivers consume PMIC operations through the public ACPM protocol handle rather than this local header.

## Risks
Function signatures must match the public ACPM operation table shape. Since bulk count is an 8-bit value here but implementation caps it at eight bytes, callers must still handle implementation-level `-EINVAL`.

## Test/Build Signals
Build signal is successful linkage of `acpm-protocol.o`. Runtime signal is that ACPM clients can call PMIC operations through the handle ops without unresolved symbols or signature mismatches.
