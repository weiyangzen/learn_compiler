# Research: sources/linux/arch/arm/mach-omap2/ti81xx.h

## Purpose
Address-definition header for TI81xx control/PRCM/interrupt regions. Its main job is to provide base addresses and a TAP-base adjustment compatible with generic OMAP revision-detection code.

## Important APIs/Data Structures
Notable constants/macros: `__ASM_ARCH_TI81XX_H`, `L4_SLOW_TI81XX_BASE`, `TI81XX_SCM_BASE`, `TI81XX_CTRL_BASE`, `TI81XX_PRCM_BASE`, `TI81XX_TAP_BASE`, `TI81XX_ARM_INTC_BASE`.

## Control Flow
This header has no direct runtime path. Its control impact comes from the declarations and constants it exports to sibling C/assembly files, so drift between this contract and its consumers would surface at compile time or as low-level hardware misconfiguration.

## Dependencies
Few explicit include dependencies; the file is mostly standalone declarations/data.

## Integration Points
Consumers are sibling machine files that include this header for constants, prototypes, or exported static-data declarations.

## Risks
The main hazard is stale static data: mismatched offsets, masks, or ids silently misconfigure hardware.

## Test/Build Signals
## Test/build signals
compile validation mainly comes from inclusion by sibling sources rather than dedicated tests.
