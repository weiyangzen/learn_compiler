# Research: sources/linux/arch/arm/mach-omap2/cm3xxx.h

## Purpose
This header defines OMAP3-specific CM register addresses, offsets, state semantics, and exported context-save or restore interfaces layered on top of the shared OMAP2/3 CM access header.

## Important APIs/Data Structures
Important macros include `OMAP34XX_CM_REGADDR()`, global CM registers like `OMAP3430_CM_SYSCONFIG` and `OMAP3430_CM_POLCTRL`, OMAP3-specific register offsets such as `OMAP3430_CM_CLKEN_PLL`, `OMAP3430_CM_SLEEPDEP`, and `OMAP3430_CM_CLKSTST`, and the semantic constant `OMAP34XX_CM_IDLEST_VAL`. Exported APIs are `omap3_cm_save_context()`, `omap3_cm_restore_context()`, `omap3_cm_save_scratchpad_contents()`, and `omap3xxx_cm_init()`.

## Control Flow
There is no code here, but the declarations show two major responsibilities: regular OMAP3 CM register access and suspend-resume context save/restore support.

## Dependencies
The header includes `prcm-common.h` and `cm2xxx_3xxx.h`. It is implemented by `cm3xxx.c`.

## Integration Points
`cm3xxx.c` uses the macros to implement OMAP3 clockdomain operations and CM context save/restore. Power-management code that handles OMAP3 suspend flows can call the exported save or restore helpers through this header.

## Risks
The header defines both ordinary access offsets and suspend-sensitive registers, so errors can show up only under low-power flows. The `CM_IDLEST` semantic difference from OMAP2 is especially important because wait loops depend on it.

## Test/Build Signals
Build success of `cm3xxx.c` is the main static signal. Runtime validation comes from correct OMAP3 module-ready waits and successful suspend-resume context handling.
