# Research: sources/linux/arch/arm/mach-omap2/prm3xxx.c

## Purpose
This is the OMAP3 PRM backend. It handles PRCM chained interrupt setup, reset-source decoding, DPLL3-based restart, VP event handling, I/O wakeup chain management, wakeup-source configuration, IVA2 idling/reset quirks, scratchpad save support, and OMAP3-specific powerdomain operations.

## Important APIs/data structures
- PRCM IRQ wiring: `omap3_prcm_irqs[]` and `omap3_prcm_irq_setup`.
- Reset-source translation table `omap3xxx_prm_reset_src_map[]`.
- VP abstraction via `struct omap3_vp`, `omap3_prm_vp_check_txdone()`, `omap3_prm_vp_clear_txdone()`, and `omap3_prm_vcvp_{read,write,rmw}()`.
- OMAP3 powerdomain ops exported as `omap3_pwrdm_operations`.
- Backend registration table `omap3xxx_prm_ll_data`.

## Control flow
`omap3xxx_prm_init()` initializes the legacy clock provider, sets feature flags such as I/O wakeup, and registers the backend. Later, `omap3xxx_prm_late_init()` selects the correct I/O chain reconfiguration routine, resolves the IRQ from device tree, enables I/O wakeup, and registers the chained PRCM handler. PM init can call `omap3_prm_init_pm()` to set wakeup sources, clear reset flags, clear pending PRCM IRQs, idle IVA2, and pulse the modem reset quirk. During runtime, generic PRM and powerdomain code call into this file for reset handling, VP events, state reads, and wakeup IRQ clearing.

## Dependencies
- Depends on `soc.h`, `common.h`, `vp.h`, `powerdomain.h`, `prm3xxx.h`, `prm2xxx_3xxx.h`, `cm2xxx_3xxx.h`, `prm-regbits-34xx.h`, `cm3xxx.h`, `cm-regbits-34xx.h`, and `clock.h`.
- Uses device-tree IRQ lookup from `<linux/of_irq.h>`.

## Integration points
- `prm_common.c` consumes the registered `omap3xxx_prm_ll_data` and the `omap3_prcm_irq_setup` chained IRQ description.
- VP and voltage code use `omap3_prm_vcvp_*` and TXDONE helpers.
- OMAP3 suspend code relies on scratchpad state saved by `omap3_prm_save_scratchpad_contents()` and on the wakeup/I/O chain state established here.

## Risks
- Several paths encode hardware quirks: older revisions need a fallback I/O chain toggle, IVA2 may block retention unless forcibly idled, and wakeup clearing loops must reopen clocks to clear sticky status.
- The file mixes boot-time setup, interrupt plumbing, and powerdomain logic; regressions can cascade across PM features.
- Some comments already flag uncertain timing (`udelay()` choice) and historic errata-sensitive behavior.

## Test/build signals
- Compile-time signal through linkage of powerdomain ops, VP helpers, and chained IRQ setup.
- Runtime signal through successful OMAP3 suspend/resume, PRCM wakeup delivery, reset-source reporting, and restart behavior.
