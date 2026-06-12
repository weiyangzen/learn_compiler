# Research: sources/linux/drivers/firmware/samsung/exynos-acpm-dvfs.h

## Purpose
This private header declares the ACPM DVFS helper functions used by the core Exynos ACPM protocol driver to populate its DVFS operation table.

## Important APIs/Data Structures
The declarations are `acpm_dvfs_set_rate()` and `acpm_dvfs_get_rate()`, both taking an `acpm_handle`, an ACPM channel ID, and a clock ID. `set_rate` also takes a target rate, while `get_rate` returns an `unsigned long` rate.

## Control Flow
The header has no runtime control flow. It enables `exynos-acpm.c` to reference helper functions implemented in `exynos-acpm-dvfs.c` when assigning operation pointers.

## Dependencies
The header depends on Linux integer types and a forward declaration of `struct acpm_handle`. The implementation depends on the core transfer API.

## Integration Points
`exynos-acpm.c` includes this header and assigns the functions to `handle.ops.dvfs_ops`. Client clock drivers use the public ACPM protocol handle ops rather than including this private header directly.

## Risks
Signature mismatches here would break the composite build or cause incorrect operation-table assignment. The header intentionally does not expose command encoding details, so helper implementation and public operation-table expectations must stay synchronized.

## Test/Build Signals
The main build signal is successful compilation and linking of `acpm-protocol.o`. Runtime validation is indirect through ACPM clock clients successfully invoking DVFS operations.
