# Research: sources/linux/arch/arm/mach-omap2/prm44xx.c

## Purpose
This file implements the OMAP4-style PRM backend reused by OMAP4, OMAP5, DRA7, and AM43xx adaptations. It provides chained PRCM IRQ handling data, reset-source decoding, VP status helpers, I/O wakeup chain control, context-loss helpers, powerdomain operations, AM43xx context save/restore hooks, and backend registration.

## Important APIs/data structures
- PRCM IRQ setup via `omap4_prcm_irqs[]`, `omap4_prcm_irq_setup`, and `struct omap_prm_irq_context`.
- Reset-source map `omap44xx_prm_reset_src_map[]`.
- VP abstraction `struct omap4_vp` with `omap4_prm_vp_check_txdone()`, `omap4_prm_vp_clear_txdone()`, and `omap4_prm_vcvp_{read,write,rmw}()`.
- Powerdomain operations exported as `omap4_pwrdm_operations`.
- Backend descriptor `omap44xx_prm_ll_data` and boot input `prm_init_data`.

## Control flow
`omap44xx_prm_init()` initializes partition bases, propagates feature flags, records the device-instance offset, adapts the IRQ register layout for AM43xx, optionally registers a CPU PM notifier for AM43xx off-mode context loss, and registers the backend with `prm_register()`. Later, `omap44xx_prm_late_init()` resolves the device-tree IRQ, enables I/O wakeup, and installs the chained handler through `omap_prcm_register_chain_handler()`. Runtime consumers then use the generic PRM API and powerdomain framework, which dispatch into this file for reset-source reads, hard-reset operations via `prminst44xx.c`, VP TXDONE handling, context-loss queries, and power-state transitions.

## Dependencies
- Depends on `cpu_pm.h`, DT IRQ/of helpers, `soc.h`, `iomap.h`, `common.h`, `vp.h`, `prm44xx.h`, `prcm43xx.h`, `prm-regbits-44xx.h`, `prcm44xx.h`, `prminst44xx.h`, `powerdomain.h`, and `pm.h`.
- Reuses partition-aware PRM instance helpers from `prminst44xx.c`.

## Integration points
- `prm_common.c` consumes the registered backend and chained IRQ setup.
- `prminst44xx.c` supplies the actual partitioned register access and hard-reset implementation used here.
- AM43xx suspend code depends on the CPU PM notifier saving/restoring PRM IRQ and PMCTRL state when off mode destroys context.
- Voltage code can use the VCVP helpers when `PRM_HAS_VOLTAGE` is set.

## Risks
- This file multiplexes several SoC families through one implementation; AM43xx-specific adjustments are especially easy to break because they override OMAP4 defaults at runtime.
- Some helpers still expose deprecated context-loss semantics or write `0xffffffff` to clear context flags, including reserved bits.
- Powerdomain transition waiting and I/O wakeup sequencing rely on polling loops and hardware timing assumptions.

## Test/build signals
- Compile-time signal via successful linkage of `omap4_pwrdm_operations`, chained IRQ callbacks, and `prm_register()` backend hooks.
- Runtime signal through correct OMAP4+/AM43xx suspend/resume, PRCM wake IRQ delivery, VP completion reporting, and reset-source decoding.
