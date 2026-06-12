# Research: sources/linux/drivers/ras/amd/atl/Kconfig

## Purpose
This Kconfig file defines the AMD Address Translation Library and optional PRM support used by RAS error handling to translate AMD normalized or UMC MCA addresses to system physical addresses.

## Important APIs/Data Structures
- `CONFIG_AMD_ATL`: tristate AMD Address Translation Library.
- Dependencies: `AMD_NB`, `X86_64`, `RAS`, `AMD_NODE`, and `MEMORY_FAILURE`.
- `CONFIG_AMD_ATL_PRM`: enabled by default when `AMD_ATL` and `ACPI_PRMT` are present.

## Control Flow
- Kconfig has no runtime flow. It gates compilation of `amd_atl.o` and optional PRM code.

## Dependencies
- Requires AMD northbridge and node infrastructure, x86-64, RAS, and memory failure handling.
- PRM support depends on ACPI PRMT.

## Integration Points
- `drivers/ras/Kconfig` sources this file only inside the `RAS` menu.
- `Makefile` uses `CONFIG_AMD_ATL` and `CONFIG_AMD_ATL_PRM` to select core ATL and PRM objects.
- `RAS_FMPM` depends on `AMD_ATL`.

## Risks
- The library is hardware-specific; enabling it without matching AMD Data Fabric hardware should result in init-time no-op/failure, not useful functionality.
- PRM support is automatically enabled when available, changing address-translation backend coverage.

## Test/Build Signals
- Compile tests should cover `AMD_ATL=m/y` and `AMD_ATL_PRM=y`.
- Runtime init requires matching AMD Zen/SMCA systems with AMD NB discovery.
