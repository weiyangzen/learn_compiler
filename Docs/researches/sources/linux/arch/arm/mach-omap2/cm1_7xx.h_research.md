# Research: sources/linux/arch/arm/mach-omap2/cm1_7xx.h

## Purpose
This auto-generated header defines DRA7xx `CM_CORE_AON` instance offsets and clockdomain offsets. It is the addressing source for the always-on PRCM block used by DRA7xx clockdomain data and CM code.

## Important APIs/Data Structures
Important macros include `DRA7XX_CM_CORE_AON_BASE`, `DRA7XX_CM_CORE_AON_REGADDR(inst, reg)`, instance offsets for `MPU`, `DSP1`, `DSP2`, `IPU`, `EVE1-4`, `RTC`, and `VPE`, plus matching `*_CDOFFS` definitions.

## Control Flow
No code executes here. Consumer code uses the macros to populate `struct clockdomain` metadata or to calculate register addresses.

## Dependencies
The header depends on the broader OMAP register-mapping environment and is consumed directly by `clockdomains7xx_data.c` and DRA7xx CM access code.

## Integration Points
`clockdomains7xx_data.c` maps these constants into `.cm_inst` and `.clkdm_offs` fields for DRA7xx always-on clockdomains. Any DRA7xx backend that needs absolute addresses can also use `DRA7XX_CM_CORE_AON_REGADDR()`.

## Risks
The DRA7xx file covers many heterogeneous engines, so a wrong offset can route operations to the wrong DSP, EVE, or IPU sub-block. Since the file is generated, manual adjustments can be lost or become inconsistent with the generation source.

## Test/Build Signals
There are no local tests. Successful compilation of DRA7xx clockdomain code is the build signal. Runtime validation comes from correct registration and control of always-on DRA7xx clockdomains.
