# Research: sources/linux/arch/arm/mach-omap2/prm-regbits-34xx.h

## Purpose
This header captures OMAP34xx PRM bit definitions for voltage processor control, wakeup-group selection, reset causes, logic/memory last-state reporting, and specialized PM fields.

## Important APIs/data structures
- Voltage control masks like `OMAP3430_VPENABLE_MASK`, `OMAP3430_FORCEUPDATE_MASK`, and error/voltage field masks.
- Wakeup group-selection masks for GPIO, GPT, UART, and MCBSP sources.
- Reset bits such as `OMAP3430_RST1_IVA2_MASK` through `RST3_IVA2_MASK` and global reset cause shifts.
- Previous-state masks such as `OMAP3430_LASTPOWERSTATEENTERED_MASK` and memory-bank last-state masks.

## Control flow
The file is declarative. `prm3xxx.c` consumes it heavily for wakeup configuration, IRQ/status handling, IVA2 reset/idle forcing, VP status checks, and previous-state reporting in powerdomain ops.

## Dependencies
- Includes `prm3xxx.h` for related register offsets.
- Used by OMAP3 PRM, VP, and PM assembly support.

## Integration points
- `omap3_prm_init_pm()` uses the wakeup and group-select masks.
- `omap3xxx_prm_reset_src_map`, `omap3xxx_prm_iva_idle()`, and `omap3_pwrdm_*` helpers all depend on these definitions.

## Risks
- The header spans many unrelated subfeatures; incorrect macro selection is easy.
- Earlier/later OMAP3 revisions differ in some capabilities, so not every bit is universally valid.

## Test/build signals
- Strong compile-time signal from `prm3xxx.c` and OMAP3 PM code.
- Runtime signal through successful OMAP3 wakeup routing, VP event handling, and suspend/resume state accounting.
