# Research: sources/linux/arch/arm/mach-omap2/cm1_54xx.h

## Purpose
This auto-generated header defines the OMAP54xx `CM_CORE_AON` base address, instance offsets, and clockdomain offsets. It provides register-location metadata for always-on core clock-management logic on OMAP5.

## Important APIs/Data Structures
Its API is entirely macro-based: `OMAP54XX_CM_CORE_AON_BASE`, `OMAP54XX_CM_CORE_AON_REGADDR(inst, reg)`, instance offsets for `CKGEN`, `MPU`, `DSP`, and `ABE`, and corresponding `*_CDOFFS` constants.

## Control Flow
There is no local control flow. The header is consumed by code that maps or accesses OMAP54xx CM registers.

## Dependencies
It relies on the wider OMAP platform macro environment, especially `OMAP2_L4_IO_ADDRESS`. Consumers include OMAP5 CM and clockdomain code.

## Integration Points
Clockdomain data files and OMAP4/OMAP5-style CM backends use these offsets to identify the correct `CM_CORE_AON` instance and clockdomain register block. It fits into the same addressing model used by `cm2_54xx.h`.

## Risks
As a pure offset header, the main risk is silent register misaddressing. Because OMAP54xx has both always-on and core CM blocks, mixing `CM_CORE_AON` offsets with `CM_CORE` offsets would be easy and damaging.

## Test/Build Signals
The build signal is successful compilation of OMAP5 PRCM code that includes the header. Runtime confidence comes from correct OMAP54xx module and clockdomain access paths.
