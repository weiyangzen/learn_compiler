# Research: sources/linux/arch/arm/mach-omap2/prm-regbits-44xx.h

## Purpose
This header defines OMAP4-class PRM bitfields for reset-source decoding, I/O wakeup control, logic/memory power-state fields, voltage-processor status, and other PM control bits.

## Important APIs/data structures
- Reset and wakeup bits such as `OMAP4430_GLOBAL_WARM_SW_RST_SHIFT`, `OMAP4430_GLOBAL_WUEN_MASK`, and `OMAP4430_WUCLK_*` masks.
- Logic/memory state fields like `OMAP4430_LASTPOWERSTATEENTERED_MASK`, `OMAP4430_LOGICRETSTATE_MASK`, and bank state masks.
- VP status bits such as `OMAP4430_VP_MPU_TRANXDONE_ST_MASK`, `...CORE...`, and `...IVA...`.

## Control flow
Declarative only. `prm44xx.c` uses these masks to implement reset-source mapping, I/O chain reconfiguration, powerdomain state transitions, context-loss helpers, and VP IRQ handling.

## Dependencies
- No direct includes; it is pulled by OMAP4+ PRM and PRM instance code.

## Integration points
- `omap44xx_prm_reset_src_map`, `omap44xx_prm_enable_io_wakeup()`, `omap4_pwrdm_*`, and VP helpers in `prm44xx.c` all depend on these definitions.
- `prminst44xx.c` uses the warm-reset bit when performing global software reset.

## Risks
- This header is reused for OMAP4, OMAP5, DRA7, and partially AM43xx-backed flows, but not all fields apply equally.
- Incorrect use of status-vs-control masks would silently break powerdomain logic.

## Test/build signals
- Compile-time signal from OMAP4+ PRM code.
- Runtime signal through PRCM IRQ behavior, reset-source reporting, and low-power state programming.
