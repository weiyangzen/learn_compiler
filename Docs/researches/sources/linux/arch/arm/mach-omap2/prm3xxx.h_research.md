# Research: sources/linux/arch/arm/mach-omap2/prm3xxx.h

## Purpose
This header defines OMAP3 PRM base addressing, module-relative register addresses, and many OMAP3-specific register offsets used by PRM, VP, and PM code.

## Important APIs/data structures
- `OMAP3430_PRM_BASE` and `OMAP34XX_PRM_REGADDR()` derive physical addresses.
- Instance/module register address macros for OCP, GR, WKUP, CORE, PER, EMU, DSS, USBHOST, and more.
- Offsets such as `OMAP3_PRM_IRQSTATUS_MPU_OFFSET`, `OMAP3_PRM_CLKSRC_CTRL_OFFSET`, `OMAP3_PRM_CLKSEL_OFFSET`, voltage-control offsets, and scratchpad-relevant PM registers.
- Prototypes include `omap3xxx_prm_init()`, `omap3_prm_init_pm()`, `omap3xxx_prm_clear_global_cold_reset()`, and `omap3_prm_save_scratchpad_contents()`.

## Control flow
Declarative definitions from this header drive nearly every register access in `prm3xxx.c` and some OMAP3 assembly PM paths.

## Dependencies
- Pulls in `prm44xx_54xx.h`-style shared expectations only indirectly through other headers; primary users are OMAP3 PRM code and suspend assembly.

## Integration points
- `prm3xxx.c` uses the instance and offset macros pervasively.
- `sleep34xx.S` references PRM base and related PM offsets consistent with this header’s layout.

## Risks
- The header is large and mixes address macros, offsets, and prototypes, making accidental misuse likely.
- Some register names differ between 3430 ES revisions, so callers must select the correct macro for the targeted hardware.

## Test/build signals
- Strong compile-time signal from heavy inclusion in OMAP3 PM code.
- Runtime signal via correct OMAP3 register access for wakeups, resets, voltage, and suspend/resume state.
