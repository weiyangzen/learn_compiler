# Research: sources/linux/arch/arm/mach-omap2/prm2xxx.h

## Purpose
This header defines OMAP2 PRM register offsets and exposes OMAP2-specific clockdomain helpers layered on the common OMAP2/3 PRM accessor API.

## Important APIs/data structures
- Shared and OMAP2-specific register offsets such as `OMAP2_PM_PWSTCTRL`, `OMAP2_PM_PWSTST`, `OMAP2_RM_RSTCTRL`, and `OMAP24XX_PRCM_IRQSTATUS_DSP`.
- Exported helpers `omap2xxx_clkdm_sleep()` and `omap2xxx_clkdm_wakeup()`.

## Control flow
The header is declarative. Low-level OMAP2 PRM code uses these offsets to program PM and RM registers, while higher clockdomain code can call the exported sleep/wakeup helpers implemented in `prm2xxx.c`.

## Dependencies
- Includes `prcm-common.h`, `prm.h`, and `prm2xxx_3xxx.h`.

## Integration points
- `prm2xxx.c` includes this header for OMAP2 register naming.
- Assembly and PM code can reuse the common register offsets defined here for direct access.

## Risks
- Some offsets are shared with OMAP3 while others are OMAP2-only; callers need to distinguish them.
- DSP-specific IRQ register names are niche and easy to misuse.

## Test/build signals
- Compile-time inclusion in OMAP2 PRM code.
- Runtime signal through correct addressing of OMAP2 PM/RM registers.
