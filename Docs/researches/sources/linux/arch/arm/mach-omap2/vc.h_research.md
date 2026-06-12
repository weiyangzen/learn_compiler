# Research: sources/linux/arch/arm/mach-omap2/vc.h

## Purpose
Public contract for the OMAP Voltage Controller layer. It defines the common/channel register-description structs, exported VC instances, per-domain VC policy data, and the pre/post-scale APIs used by the voltage core and VP layer.

## Important APIs/Data Structures
Notable callable symbols: `omap3_vc_set_pmic_signaling`, `omap4_vc_set_pmic_signaling`, `omap_vc_init_channel`.
Notable structs/types: `voltagedomain`, `omap_vc_common`, `omap_vc_channel`, `omap_vc_param`.
Notable constants/macros: `__ARCH_ARM_MACH_OMAP2_VC_H`, `OMAP_VC_CHANNEL_DEFAULT`, `OMAP_VC_CHANNEL_CFG_MUTANT`.

## Control Flow
This header has no direct runtime path. Its control impact comes from the declarations and constants it exports to sibling C/assembly files, so drift between this contract and its consumers would surface at compile time or as low-level hardware misconfiguration.

## Dependencies
Direct include dependencies: `linux/kernel.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
Consumers are sibling machine files that include this header for constants, prototypes, or exported static-data declarations. Most visible integration points are `omap_vc_init_channel`.

## Risks
No special algorithmic risk stands out, but this machine-layer code still has high blast radius because it runs during boot and hardware bring-up.

## Test/Build Signals
## Test/build signals
compile validation mainly comes from inclusion by sibling sources rather than dedicated tests.
