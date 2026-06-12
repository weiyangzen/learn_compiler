# Research: sources/linux/drivers/ras/Kconfig

## Purpose
This Kconfig file defines the top-level Reliability, Availability, and Serviceability menu and selects subordinate RAS features, including architecture-specific x86 RAS, AMD ATL, and FRU Memory Poison Manager support.

## Important APIs/Data Structures
- `menuconfig RAS`: top-level boolean enabling RAS feature configuration.
- Sources `arch/x86/ras/Kconfig` and `drivers/ras/amd/atl/Kconfig` when `RAS` is enabled.
- `CONFIG_RAS_FMPM`: tristate FRU Memory Poison Manager, default module, depending on `AMD_ATL` and `ACPI_APEI`.

## Control Flow
- Kconfig has no runtime flow. It controls which RAS sources are visible and which objects are built.
- The `if RAS` block gates subordinate Kconfig inclusion and `RAS_FMPM`.

## Dependencies
- Architecture x86 RAS Kconfig and AMD ATL Kconfig are external sourced fragments.
- `RAS_FMPM` depends on AMD Address Translation Library and ACPI APEI support.

## Integration Points
- Feeds `drivers/ras/Makefile` through `CONFIG_RAS`, `CONFIG_RAS_FMPM`, and subordinate symbols.
- Provides the configuration root required by `CONFIG_AMD_ATL`.

## Risks
- Disabling `RAS` hides AMD ATL and FMPM, even if lower-level dependencies are otherwise present.
- `RAS_FMPM` defaulting to module can add persistent-memory-poison functionality automatically when dependencies are enabled.

## Test/Build Signals
- Kconfig builds should verify that `RAS=n` omits subordinate RAS choices and `RAS=y` exposes AMD ATL.
- `CONFIG_RAS_FMPM=m` should produce the AMD FMPM object when `AMD_ATL` and `ACPI_APEI` are enabled.
