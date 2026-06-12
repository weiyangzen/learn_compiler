# Research: sources/linux/arch/arm/mach-omap2/am33xx.h

## Purpose
Defines base physical addresses for key AM33xx and AM43xx register regions used by low-level mach-omap2 code.

## Important APIs/data structures
- Base address macros `L4_SLOW_AM33XX_BASE`, `AM33XX_SCM_BASE`, `AM33XX_CTRL_BASE`, `AM33XX_PRCM_BASE`, `AM43XX_PRCM_BASE`, and `AM33XX_TAP_BASE`.

## Control flow
None. It is a pure address-definition header.

## Dependencies
Minimal; consumers need only include this header and the usual kernel types/macros from elsewhere.

## Integration points
Supports low-level control/PRCM/TAP access in AM33xx/AM43xx mach code, including restart and early SoC initialization paths.

## Risks
Any address mistake here would propagate into multiple low-level users and cause broad MMIO failures. The header is intentionally sparse, so consumers must know the register offsets separately.

## Test/build signals
Compilation of AM33xx/AM43xx users is the build signal. Runtime validation comes from correct register access in the dependent code paths.
