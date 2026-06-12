# Research: sources/linux/arch/arm/mach-omap2/vp.h

## Purpose
Public interface for the OMAP Voltage Processor layer. It describes common/per-instance VP register layouts, transaction-done callbacks, timeout constants, and the exported scaling/enable APIs.

## Important APIs/Data Structures
Notable callable symbols: `u32`, `void`, `omap_vp_init`, `omap_vp_enable`, `omap_vp_disable`.
Notable structs/types: `voltagedomain`, `omap_vp_ops`, `omap_vp_common`, `omap_vp_instance`, `omap_vp_param`.
Notable constants/macros: `__ARCH_ARM_MACH_OMAP2_VP_H`, `VP_IDLE_TIMEOUT`, `VP_TRANXDONE_TIMEOUT`.

## Control Flow
This header has no direct runtime path. Its control impact comes from the declarations and constants it exports to sibling C/assembly files, so drift between this contract and its consumers would surface at compile time or as low-level hardware misconfiguration.

## Dependencies
Direct include dependencies: `linux/kernel.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
Consumers are sibling machine files that include this header for constants, prototypes, or exported static-data declarations. Most visible integration points are `omap_vp_init`.

## Risks
No special algorithmic risk stands out, but this machine-layer code still has high blast radius because it runs during boot and hardware bring-up.

## Test/Build Signals
## Test/build signals
compile validation mainly comes from inclusion by sibling sources rather than dedicated tests.
