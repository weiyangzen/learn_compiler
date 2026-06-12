# Research: sources/linux/arch/arm/mach-omap2/voltage.h

## Purpose
Primary data-model header for OMAP voltage management. It defines `struct voltagedomain`, PMIC capability descriptors, VFSM/VC/VP parameter structs, and the public APIs used by SoC data files and SmartReflex/PM code.

## Important APIs/Data Structures
Notable callable symbols: `u32`, `void`, `long`, `u8`, `omap_voltage_late_init`, `omap2xxx_voltagedomains_init`, `omap3xxx_voltagedomains_init`, `omap44xx_voltagedomains_init`.
Notable structs/types: `powerdomain`, `omap_vfsm_instance`, `voltagedomain`, `list_head`, `omap_vc_channel`, `omap_vp_instance`, `omap_voltdm_pmic`, `omap_vp_param`.
Notable constants/macros: `__ARCH_ARM_MACH_OMAP2_VOLTAGE_H`, `OMAP3_CLKSETUP`, `OMAP3_VOLTOFFSET`, `OMAP3_VOLTSETUP2`, `OMAP3430_VP1_VLIMITTO_VDDMIN`, `OMAP3430_VP1_VLIMITTO_VDDMAX`, `OMAP3430_VP2_VLIMITTO_VDDMIN`, `OMAP3430_VP2_VLIMITTO_VDDMAX`.

## Control Flow
This header has no direct runtime path. Its control impact comes from the declarations and constants it exports to sibling C/assembly files, so drift between this contract and its consumers would surface at compile time or as low-level hardware misconfiguration.

## Dependencies
Direct include dependencies: `linux/err.h`, `linux/platform_data/voltage-omap.h`, `vc.h`, `vp.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
Consumers are sibling machine files that include this header for constants, prototypes, or exported static-data declarations. Most visible integration points are `voltdm_init`, `omap_voltage_late_init`.

## Risks
No special algorithmic risk stands out, but this machine-layer code still has high blast radius because it runs during boot and hardware bring-up.

## Test/Build Signals
## Test/build signals
compile validation mainly comes from inclusion by sibling sources rather than dedicated tests.
