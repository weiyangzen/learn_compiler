# Research: sources/linux/arch/arm/mach-omap2/pm.h

## Purpose
Collects mach-omap2 PM declarations, feature-gated helper stubs, erratum flags, and common PM constants shared by OMAP PM implementation files.

## Important APIs/Data Structures
- Declares SoC PM entry points such as `omap3_pm_init()`, `omap4_pm_init()`, `amx3_common_pm_init()` consumers, suspend helpers, and SRAM-resident low-level functions.
- Exposes global PM state such as `enable_off_mode`, `pm34xx_errata`, and `pm44xx_errata`.
- Defines erratum-bit macros and OMAP4 voltage-processor constants.
- Provides config-guarded inline stubs for optional subsystems like CPU idle, SmartReflex, TWL, and CPCAP.

## Control Flow
- Header-only, but it encodes feature-dependent behavior by substituting inline no-op or error-return stubs when optional PM components are not built.

## Dependencies
- Depends on Linux error codes and `powerdomain.h`.

## Integration Points
- Included broadly by PM, PMIC, and powerdomain code in mach-omap2.
- Serves as the thin contract layer between generic PM glue in `pm.c` and SoC-specific backends.

## Risks
- Because the header hides optional features behind stubs, missing configuration can degrade functionality quietly at runtime unless callers check return codes.
- Shared globals and erratum flags mean misuse in one file can influence PM behavior elsewhere.

## Test/Build Signals
- Build signal is successful compilation across many configuration combinations.
- Runtime signal depends on callers correctly respecting feature stubs and erratum flags.
